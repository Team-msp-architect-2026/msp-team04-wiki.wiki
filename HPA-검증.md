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

## 11. 첨부하면 좋은 캡처

GitHub Wiki에는 다음 캡처를 함께 첨부하면 좋다.

| 캡처 | 설명 |
| --- | --- |
| Locust hpa.html 화면 | HPA 검증용 부하 테스트 결과 |
| Grafana replica 그래프 | replica 증가 확인 |
| Grafana CPU 그래프 | CPU 사용률 증가 확인 |
| kubectl get hpa 영상 캡처 | HPA scale-out 확인 |
| baseline-1000.html | 1,000 users 통과 결과 |
| scale-5000.html | 5,000 users 한계 결과 |
| scale-10000.html | 10,000 users 중단 결과 |

---

## 12. 최종 요약

이번 HPA 검증을 통해 backend-api는 부하 증가에 따라 replica가 1개에서 최대 10개까지 증가하는 것을 확인하였다.

1,000 users까지는 HPA scale-out을 통해 요청을 처리할 수 있었지만, 5,000 users부터는 maxReplicas 한계와 backend-api 리소스 병목으로 인해 실패율이 급격히 증가하였다.

따라서 현재 Dev 환경 기준으로 HPA 기능은 정상 동작하나, 5,000 users 이상을 목표로 할 경우 HPA maxReplicas 상향과 Node/Pod 리소스 증설이 필요하다.
