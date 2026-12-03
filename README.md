# Evaluación Parcial N°3 — DOY0101 (Ingeniería DevOps)
**Observabilidad de Microservicios con Istio, Kiali y AWS CloudWatch**

* **Estudiante:** Marcelo Salgado
* **Asignatura:** DOY0101 - Ingeniería DevOps
* **Clúster EKS:** `cluster-ep3-istio` (`us-east-1`, Kubernetes `1.32`, 2 nodos `t3.medium` bajo `LabRole`)

---

## 1. Arquitectura de Observabilidad Desplegada

La solución implementa una arquitectura de observabilidad en dos niveles complementarios sobre Amazon EKS:

1. **Observabilidad a nivel de Malla de Servicios (Istio + Prometheus + Kiali):**
   * **Istio (`profile=demo`):** Inyecta proxies sidecar **Envoy** en cada pod del namespace `default` (`2/2 Running`), interceptando el tráfico entrante y saliente entre microservicios.
   * **Prometheus:** Recolecta métricas de telemetría de capa 7 (L7) generadas por los sidecars Envoy (tasa de peticiones, códigos HTTP, latencias y errores).
   * **Kiali:** Consume las métricas de Prometheus y la topología de Kubernetes para construir el grafo en tiempo real de la aplicación **Bookinfo** (`istio-ingressgateway` -> `productpage` -> `details` / `reviews v1-v3` / `ratings`).

2. **Observabilidad a nivel de Infraestructura (AWS CloudWatch — Diseño Arquitectónico):**
   * **Rol diferenciado:** Mientras Kiali + Prometheus se enfocan en el **tráfico L7, latencias entre microservicios y salud lógica de la malla**, AWS CloudWatch (mediante Container Insights y CloudWatch Logs) monitorea la **infraestructura subyacente** (uso de CPU, memoria, red y disco de los nodos EC2 `t3.medium` y contenedores, además de la retención centralizada de logs).
   * **Toma de decisiones técnicas:** Combinar ambas capas permite aislar si una degradación de servicio se debe a un cuello de botella en la aplicación/enrutamiento (visible en las latencias en ms de Kiali) o a saturación de hardware en los nodos worker (visible en CloudWatch).

---

## 2. Evidencias de Implementación y Operación

### 2.1 Creación del Clúster EKS con `eksctl` y `LabRole` (IE1)
Se configuró `cluster.yaml` reutilizando el rol `arn:aws:iam::505943779963:role/LabRole` sin crear roles IAM nuevos, desplegando 2 nodos `t3.medium` operativos:

![Nodos EKS Ready](evidencias/Captura1.png)

### 2.2 Instalación de Istio e Inyección de Sidecars en Bookinfo (IE2)
Tras habilitar `istio-injection=enabled` en el namespace `default`, todos los microservicios de Bookinfo quedaron desplegados con su contenedor de aplicación y su proxy Envoy (`2/2 Running`):

![Pods Bookinfo 2/2 Running](evidencias/Captura2.png)

### 2.3 Exposición de Kiali y Prometheus mediante LoadBalancer (IE3)
Se instalaron los complementos de Prometheus y Kiali, exponiendo el servicio `kiali` como `LoadBalancer` en AWS:

![Servicios Istio System](evidencias/Captura3.png)

### 2.4 Grafo de la Malla de Servicios con Tráfico Real (IE3)
Mediante inyección de peticiones HTTP hacia `/productpage`, se validó en Kiali el flujo completo de dependencias y latencias entre versiones (`reviews` v1, v2 y v3):

![Grafo de Kiali](evidencias/Captura4.png)

### 2.5 Limpieza Completa de Recursos y Control de Costos (IE6)
Al finalizar las pruebas, se eliminaron primero los servicios tipo `LoadBalancer` y posteriormente el clúster completo mediante `eksctl delete cluster` para evitar cargos residuales en el Learner Lab:

![Limpieza EKS](evidencias/Captura5.png)

---

## 3. Reflexiones Individuales

### Reflexión — Marcelo Salgado
> Desplegar este laboratorio sobre EKS me permitió aterrizar en la práctica cómo funciona una malla de servicios sin tocar el código de la aplicación: al etiquetar el namespace y ver los pods pasar a `2/2 Running`, queda súper claro cómo el proxy sidecar de Envoy intercepta el tráfico para que Prometheus y Kiali muestren en vivo las rutas y latencias entre microservicios. También me dejó como aprendizaje operativo la importancia de adaptar los manifiestos a las restricciones reales del entorno —como reutilizar el `LabRole` y ajustar la versión de Kubernetes— y de gestionar bien el ciclo de vida de los recursos en la nube, eliminando los balanceadores y forzando el borrado limpio del clúster para no dejar costos corriendo en el laboratorio.

---

## 4. Declaración de Uso de Inteligencia Artificial
De acuerdo con las directrices de integridad académica de Duoc UC, se declara que se utilizó asistencia de IA (Gemini) como apoyo técnico para la depuración de comandos de `eksctl`/`istioctl` y la estructuración de la documentación en Markdown. Toda la ejecución en AWS Academy, validación de manifiestos y las reflexiones individuales fueron realizadas de forma autónoma por el estudiante.
