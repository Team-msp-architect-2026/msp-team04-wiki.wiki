# 📈 HPA 오토스케일 검증

## 1. 검증 목적

MoMent Backend API에 부하가 발생했을 때 Kubernetes HPA가 정상적으로 replica를 증가시키는지 확인하였다.

이번 검증의 핵심 목적은 다음과 같다.

- 부하 증가 시 backend-api Pod replica가 증가하는지 확인
- HPA가 CPU 사용률을 기준으로 scale-out을 수행하는지 확인
- 부하 단계가 증가할수록 replica 수가 함께 증가하는지 확인
- maxReplicas 도달 이후 추가 확장이 제한되는지 확인
- HPA 한계가 부하 테스트 결과에 어떤 영향을 주는지 확인

---

## 2. 검증 환경

| 항목 | 내용 |
| --- | --- |
| Cluster | moment-dev-eks-cluster |
| Namespace | moment-dev |
| Target Deployment | backend-api |
| Autoscaler | Kubernetes HPA |
| Load Tool | Locust |
| Result Path | monitoring/locust/results/m5-load |
| 검증 방식 | Locust 부하 증가에 따른 HPA replica 변화 관측 |

---

## 3. HPA 검증 방식

HPA 검증은 Locust 부하 테스트와 함께 진행하였다.

테스트 중 다음 항목을 관찰하였다.

```bash
kubectl get hpa -n moment-dev -o wide
kubectl get deploy -n moment-dev -o wide
kubectl get pods -n moment-dev -o wide
kubectl top pods -n moment-dev --containers
```

Grafana에서도 다음 지표를 함께 확인하였다.

- backend-api CPU 사용률
- backend-api memory 사용률
- backend-api replica 수
- Pod별 resource 사용량
- request count
- request latency
- error rate

---

## 4. 부하 단계별 HPA 변화

Locust 부하 단계별 HPA replica 변화는 다음과 같다.

| 단계 | users | failure | avg(ms) | p95(ms) | req/s | HPA replica | 결과 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| smoke | 3 | 0% | 119 | - | 1.36 | 1 | ✅ |
| small | 20 | 0% | 167 | 160 | 9.23 | 1 | ✅ |
| hpa | 50 | 0% | 148 | 120 | 23.15 | 3 | ✅ |
| medium | 100 | 0% | 178 | 200 | 45.74 | 4 | ✅ |
| high | 300 | 0.00% | 879 | 2400 | 102.29 | 8 | ✅ |
| stress | 500 | 0.02% | 1586 | 6200 | 136.05 | 9 | ✅ |
| baseline-1000 | 1000 | 0.03% | 3839 | 23000 | 164.03 | 10 | ✅ |
| scale-5000 | 5000 | 73.62% | 50195 | 67000 | 84.97 | 10 | ❌ |
| scale-10000 | 10000 | 87.43% | 58968 | 128000 | 132.94 | 6 | ❌ |

---

## 5. Scale-out 확인

초기 낮은 부하 구간에서는 HPA replica가 1개로 유지되었다.

이후 부하가 증가하면서 HPA replica가 다음과 같이 증가하였다.

```text
small      : 1 replica
hpa        : 3 replicas
medium     : 4 replicas
high       : 8 replicas
stress     : 9 replicas
baseline   : 10 replicas
```

이를 통해 부하 증가에 따라 HPA가 backend-api Pod를 scale-out하는 것을 확인하였다.

특히 `hpa` 단계에서 users 50 기준 HPA replica가 3개까지 증가하였고, 이후 `medium`, `high`, `stress`, `baseline-1000` 단계로 갈수록 replica가 점진적으로 증가하였다.

---

## 6. maxReplicas 도달 확인

`baseline-1000` 단계에서 HPA replica가 10개까지 증가하였다.

이후 `scale-5000` 단계에서도 HPA replica는 10개로 유지되었다.

이는 HPA가 더 이상 Pod를 늘리지 못하고 maxReplicas에 도달했음을 의미한다.

```text
baseline-1000: HPA 10
scale-5000   : HPA 10
```

이 시점부터는 요청량이 더 증가해도 backend-api Pod 수를 추가로 늘릴 수 없었고, 그 결과 latency와 failure rate가 급격하게 증가하였다.

---

## 7. HPA 한계와 장애 구간

`scale-5000` 단계에서 다음 문제가 발생하였다.

- failure rate 73.62%
- avg latency 50,195ms
- p95 latency 67,000ms
- p99 latency 69,000ms
- HPA replica 10개 도달

즉, HPA 자체는 정상적으로 scale-out했지만, maxReplicas 제한으로 인해 더 이상 확장할 수 없는 상태가 되었다.

`scale-10000` 단계에서는 실패율이 87.43%까지 증가하였다.

이 구간에서는 backend-api CPU 사용률도 높아졌고, 평균 응답 시간이 ALB timeout 수준에 근접하면서 요청 실패가 지속적으로 발생하였다.

---

## 8. 검증 결과

이번 HPA 검증 결과는 다음과 같다.

| 검증 항목 | 결과 |
| --- | --- |
| 낮은 부하에서 replica 유지 | 확인 |
| 부하 증가 시 scale-out | 확인 |
| 50 users 이상에서 replica 증가 | 확인 |
| 300~1,000 users 구간에서 replica 지속 증가 | 확인 |
| maxReplicas 10 도달 | 확인 |
| maxReplicas 이후 추가 확장 불가 | 확인 |
| 5,000 users 이상에서 한계 발생 | 확인 |

따라서 HPA는 설정된 기준에 따라 정상적으로 동작했지만, 현재 maxReplicas와 Node/Pod 리소스 기준으로는 5,000 users 이상 부하를 안정적으로 처리하기 어려운 것으로 판단하였다.

---

## 9. 결론

HPA는 정상적으로 scale-out을 수행하였다.

다만 현재 설정에서는 `maxReplicas=10` 제한으로 인해 1,000 users 이후 추가 확장에 한계가 발생하였다.

정리하면 다음과 같다.

```text
HPA 동작 여부: 정상
Scale-out 확인: 완료
최대 replica: 10
안정 통과 구간: baseline-1000
한계 발생 구간: scale-5000 이상
```

따라서 HPA 기능 자체는 정상 검증되었지만, 실제 대규모 트래픽 대응을 위해서는 HPA 설정과 인프라 리소스 확장이 필요하다.

---

## 10. 개선 방향

| 개선 항목 | 설명 |
| --- | --- |
| HPA maxReplicas 상향 | 10개에서 20개 이상으로 상향 검토 |
| NodeGroup 증설 | Pod가 늘어날 수 있도록 Worker Node 용량 확대 |
| CPU request/limit 조정 | backend-api Pod가 안정적으로 CPU를 사용할 수 있도록 조정 |
| targetCPUUtilization 조정 | scale-out 반응 속도와 기준 재검토 |
| JVM/thread pool 튜닝 | Pod 내부 처리량 개선 |
| DB connection pool 점검 | Pod 증가 시 DB 연결 수 병목 방지 |
| Scale-in 검증 보완 | 부하 종료 후 replica 감소 과정 캡처 추가 |
| 재부하 테스트 | 튜닝 후 1,000 / 5,000 users 재검증 |

---

## 11. 첨부 캡처 및 설명

HPA 오토스케일 검증은 Locust 부하 테스트 결과, Grafana 지표, kubectl 명령어 출력 화면을 함께 첨부하여 확인하였다.

각 캡처는 아래 접기/펼치기 항목에 정리하였다.

---

<details>
<summary><strong>11.1 Locust HPA 검증 시나리오 결과</strong></summary>

<br>

<img width="1226" height="893" alt="image" src="https://github.com/user-attachments/assets/06361af6-46d1-44da-bf15-2c11dff78c06" />

> **그림 1. Locust HPA 검증 시나리오 결과**  
> HPA 검증용 Locust 테스트를 약 10분간 수행한 결과이다.  
> 총 13,830건의 요청이 발생했으며, 실패 요청은 0건으로 확인되었다.  
> 평균 응답 시간은 148.83ms, RPS는 23.15로 측정되었다.  
> 이 캡처는 HPA 검증을 위한 부하가 정상적으로 발생했음을 보여준다.

</details>

---

<details>
<summary><strong>11.2 HPA replica 증가 확인 화면</strong></summary>

<br>

<img width="1173" height="672" alt="image" src="https://github.com/user-attachments/assets/bdb5ff2e-a8d2-4844-95e4-6046eb8d1d2a" />

> **그림 2-1. HPA scale-out 초기 구간**  
> baseline-1000 부하 테스트 중 `kubectl get hpa` 출력에서 backend-api의 HPA 상태를 확인하였다.  
> 초기에는 replica가 1개 수준에서 시작했으며, CPU 사용률이 target 기준을 초과하면서 HPA scale-out이 발생하기 시작하였다.

<br>

<img width="1173" height="672" alt="image" src="https://github.com/user-attachments/assets/3a4a913d-cee8-48e6-9740-a0409afc2ea9" />

> **그림 2-2. backend-api replica 5개 증가 확인**  
> 부하가 증가하면서 backend-api HPA replica 수가 5개까지 증가한 것을 확인하였다.  
> Grafana에서도 CPU 사용률이 증가한 상태가 함께 관측되었다.

<br>

<img width="1173" height="672" alt="image" src="https://github.com/user-attachments/assets/fa180804-ce8c-43c7-ab6e-516ecaced15a" />

> **그림 2-3. backend-api replica 8개 증가 확인**  
> 부하 테스트가 진행되면서 backend-api replica 수가 8개까지 증가하였다.  
> 이를 통해 HPA가 부하 증가에 따라 Pod 수를 점진적으로 늘리는 것을 확인하였다.

<br>

<img width="1173" height="672" alt="image" src="https://github.com/user-attachments/assets/3449da31-9bae-40e2-a5f6-2aec15e07210" />

> **그림 2-4. backend-api Pod 증가 및 Running 상태 확인**  
> `kubectl get pods -n moment-dev` 명령어를 통해 backend-api Pod가 여러 개 생성된 것을 확인하였다.  
> 일부 Pod는 생성 중이거나 Pending 상태였지만, 기존 Pod들은 Running 상태로 요청을 처리하고 있었다.  
> 이 캡처는 HPA scale-out 결과 실제 backend-api Pod 수가 증가했음을 보여준다.

<br>

> **검증 요약**  
> Locust 부하가 증가함에 따라 backend-api HPA replica 수가 1개에서 5개, 8개 이상으로 증가하는 것을 확인하였다.  
> 최종 baseline-1000 단계에서는 HPA가 최대 10개 replica까지 증가했으며, 이를 통해 현재 Dev 환경에서 1,000 users 수준까지 처리 가능함을 확인하였다.  
> 반면 5,000 users 이상에서는 HPA가 maxReplicas에 도달한 이후 추가 확장이 불가능해 병목이 발생하였다.

</details>

---

<details>
<summary><strong>11.3 Grafana CPU 사용률 그래프</strong></summary>

<br>

<img width="326" height="222" alt="image" src="https://github.com/user-attachments/assets/29887ebc-f143-48d8-b364-bb0359c031b0" />

<img width="321" height="222" alt="image" src="https://github.com/user-attachments/assets/e819aede-90da-4370-97c3-d5fa6459c74b" />


> **그림 3. backend-api CPU 사용률 변화**  
> 부하 테스트 중 backend-api Pod의 CPU 사용률이 증가하는 것을 확인하였다.  
> HPA는 CPU 사용률 증가를 기준으로 scale-out을 수행하였다.  
> 고부하 구간에서는 CPU 사용률 증가와 함께 응답 지연이 발생하였다.

</details>

---

<details>
<summary><strong>11.4 kubectl get hpa 출력 화면</strong></summary>

<br>

<img width="306" height="122" alt="image" src="https://github.com/user-attachments/assets/cadb147e-9443-4d54-8cc5-7c25cf6ed752" />

> **그림 4-1. kubectl get hpa를 통한 HPA scale-out 시작 확인**  
> 부하 테스트 중 kubectl get hpa -n moment-dev 명령어를 통해 backend-api HPA 상태를 확인하였다.  
> CPU 사용률이 target 기준을 초과하면서 backend-api replica 수가 증가하기 시작하였다.
> 이 캡처는 HPA가 부하에 반응하여 scale-out을 시작했음을 보여준다.

<img width="285" height="111" alt="image" src="https://github.com/user-attachments/assets/adf9da7d-f3e5-4016-8a70-370188a4553f" />

> **그림 4-2. kubectl get hpa를 통한 maxReplicas 도달 확인**  
> 부하가 증가하면서 backend-api HPA replica 수가 최대 10개까지 증가하였다.
> MINPODS=1, MAXPODS=10, REPLICAS=10 상태를 통해 HPA가 설정된 최대 replica 수까지 확장되었음을 확인하였다.
> 이 캡처는 Kubernetes HPA가 정상적으로 scale-out을 수행했으며, 동시에 maxReplicas 한계에 도달했음을 보여준다.

</details>

---

<details>
<summary><strong>11.5 baseline-1000 테스트 결과</strong></summary>

<br>

<img width="1173" height="672" alt="image" src="https://github.com/user-attachments/assets/b62becf6-1887-4cec-82ff-3f72dcee60ab" />

> **그림 5. baseline-1000 테스트 결과**  
> 1,000 users 기준 부하 테스트 결과이다.  
> 실패율은 0.03%로 낮게 유지되었고, HPA replica는 10개까지 증가하였다.  
> 이를 통해 현재 Dev 환경에서 1,000 users 수준까지는 테스트 통과 가능함을 확인하였다.

</details>

---

<details>
<summary><strong>11.6 scale-5000 테스트 결과</strong></summary>

<br>

<img width="1173" height="672" alt="image" src="https://github.com/user-attachments/assets/5dd256b8-4d56-49c1-b8a3-4f586d955561" />
<img width="775" height="298" alt="image" src="https://github.com/user-attachments/assets/bd222e49-ae0c-4b34-b80f-54293ee72801" />


> **그림 6. scale-5000 테스트 결과**  
> 5,000 users 부하 테스트에서는 실패율이 73.62%까지 증가하였다.  
> HPA가 maxReplicas 10개에 도달한 이후 더 이상 확장하지 못했고, 평균 응답 시간이 크게 증가하였다.  
> 이 구간부터 현재 Dev 환경의 처리 한계를 초과한 것으로 판단하였다.

</details>

---

<details>
<summary><strong>11.7 scale-10000 테스트 결과</strong></summary>

<br>

<img width="1173" height="672" alt="image" src="https://github.com/user-attachments/assets/dd502e5b-9e39-4087-9388-ee6dbc37eb1d" />

> **그림 7. scale-10000 테스트 결과**  
> 10,000 users 부하 테스트에서는 실패율이 87.43%까지 증가하였다.  
> 평균 응답 시간이 ALB timeout 수준에 근접했고, 요청 실패가 지속적으로 발생하였다.  
> 이에 따라 운영자가 수동으로 테스트를 중단하였다.

</details>

---

<details>
<summary><strong>11.8 캡처 기반 검증 요약</strong></summary>

<br>

| 캡처 | 확인 내용 |
| --- | --- |
| Locust HPA 검증 결과 | HPA 검증용 부하가 정상적으로 발생했는지 확인 |
| Grafana replica 그래프 | 부하 증가에 따른 replica 증가 확인 |
| Grafana CPU 그래프 | CPU 사용률 증가 및 HPA 동작 근거 확인 |
| kubectl get hpa 출력 | Kubernetes HPA 상태와 replica 증가 확인 |
| baseline-1000 결과 | 1,000 users 기준 테스트 통과 확인 |
| scale-5000 결과 | 5,000 users 구간에서 한계 발생 확인 |
| scale-10000 결과 | 10,000 users 구간에서 실패율 증가 및 중단 확인 |

이번 캡처들을 통해 Locust 부하 발생, HPA scale-out, maxReplicas 도달, 고부하 구간의 병목 발생을 순서대로 확인할 수 있었다.

</details>


---
## 12. 병목 개선 및 한계 분석

부하 테스트 초기에는 backend-api의 HPA 확장 범위가 낮게 설정되어 있어, 일정 수준 이상의 부하에서 빠르게 병목이 발생하였다.

이에 따라 backend-api HPA의 maxReplicas 값을 기존 2개에서 10개로 상향 조정하였다.  
이를 통해 부하 증가 시 backend-api Pod가 더 많이 scale-out될 수 있도록 개선하였다.

개선 이후 Locust 단계별 부하 테스트를 다시 수행한 결과, baseline-1000 단계까지 도달할 수 있었다.

| 구분 | 개선 전 | 개선 후 |
| --- | --- | --- |
| HPA maxReplicas | 2 | 10 |
| scale-out 가능 범위 | 제한적 | 최대 10개 replica까지 확장 |
| 안정 통과 기준 | 1,000 users 이전 병목 발생 | baseline-1000 통과 |
| 남은 한계 | 고부하 처리 불안정 | 5,000 users 이상에서 한계 발생 |

baseline-1000 테스트에서는 실패율 0.03%로 낮게 유지되었고, HPA replica가 10개까지 증가하면서 요청을 처리할 수 있었다.

다만 scale-5000 단계에서는 HPA가 maxReplicas 10개에 도달한 이후 더 이상 확장하지 못했고, 실패율이 73.62%까지 증가하였다.  
scale-10000 단계에서는 실패율이 87.43%까지 증가하여 운영자가 테스트를 수동으로 중단하였다.

따라서 이번 테스트를 통해 HPA 설정 개전으로 1,000 users 수준까지 처리 가능 범위를 확장했지만,
5,000 users 이상을 안정적으로 처리하기 위해서는 추가적인 인프라 증설과 애플리케이션 튜닝이 필요함을 확인하였다.

---

## 13. 최종 요약

이번 HPA 검증을 통해 backend-api는 부하 증가에 따라 replica가 1개에서 최대 10개까지 증가하는 것을 확인하였다.

1,000 users까지는 HPA scale-out을 통해 요청을 처리할 수 있었지만, 5,000 users부터는 maxReplicas 한계와 backend-api 리소스 병목으로 인해 실패율이 급격히 증가하였다.

따라서 현재 Dev 환경 기준으로 HPA 기능은 정상 동작하나, 5,000 users 이상을 목표로 할 경우 HPA maxReplicas 상향과 Node/Pod 리소스 증설이 필요하다.
