# Домашнее задание к занятию «Микросервисы: масштабирование»

## Задача 1: Кластеризация

### Предлагаемое решение: Kubernetes + дополнительные компоненты

Для организации инфраструктуры микросервисной архитектуры предлагаю использовать следующее решение:

**Основные компоненты:**
- **Kubernetes** - оркестратор контейнеров
- **Helm** - менеджер пакетов для Kubernetes
- **Istio** - service mesh
- **ExternalDNS** + **Ingress Controller** (nginx-ingress)
- **Horizontal Pod Autoscaler** + **Cluster Autoscaler**
- **Cert-manager** - управление TLS-сертификатами
- **HashiCorp Vault** - управление секретами
- **Prometheus** + **Grafana** - мониторинг

### Обоснование выбора:

#### 1. Поддержка контейнеров
**Kubernetes** обеспечивает полную поддержку контейнеров через:
- Docker, containerd, CRI-O как runtime
- Pod'ы как минимальную единицу развертывания
- Реестры образов (Docker Hub, Harbor, ECR, etc.)

#### 2. Обнаружение сервисов и маршрутизация
**Kubernetes Core:**
- Встроенный DNS (CoreDNS)
- Service discovery через kube-proxy
- Ingress resources для L7 маршрутизации

**Istio (Service Mesh):**
- Расширенное обнаружение сервисов
- Traffic management (canary deployments, A/B testing)
- Load balancing
- Circuit breakers

#### 3. Горизонтальное масштабирование
**Kubernetes предоставляет:**
- `kubectl scale` для ручного масштабирования
- ReplicaSets для управления количеством реплик
- Deployment для декларативного управления приложениями

#### 4. Автоматическое масштабирование
**Horizontal Pod Autoscaler (HPA):**
- Автоматическое масштабирование на основе CPU/Memory
- Custom metrics через Prometheus Adapter

**Cluster Autoscaler:**
- Автоматическое добавление/удаление узлов кластера
- Интеграция с облачными провайдерами

#### 5. Разделение ресурсов
**Namespace isolation:**
- Разделение dev/staging/prod сред
- Resource Quotas и Limit Ranges
- Network Policies (Calico, Cilium)

**Ingress/Egress контрол:**
- Ingress controllers для внешнего трафика
- Network policies для внутренней коммуникации
- Service Mesh для fine-grained контроля

#### 6. Конфигурирование и управление секретами
**Kubernetes Native:**
- ConfigMaps для конфигурации
- Secrets для чувствительных данных (base64 encoded)

**HashiCorp Vault:**
- Безопасное хранение секретов
- Dynamic secrets
- Encryption as a service
- Интеграция через CSI Driver или sidecar

### Архитектура взаимодействия:

```
External Traffic → Load Balancer → Ingress Controller → Istio Gateway → Kubernetes Services → Pods
                                                                        ↑
                                                                        Vault (Secrets)
                                                                        Prometheus (Metrics)                                                                         
```

---