# silo

![Version: 7.3.0](https://img.shields.io/badge/Version-7.3.0-informational?style=flat-square) ![AppVersion: RELEASE.2026-12-07T07-00-00Z](https://img.shields.io/badge/AppVersion-RELEASE.2026--12--07T07--00--00Z-informational?style=flat-square)

S3-Interface Libre Object Storage

**Homepage:** <https://silo.pgsty.com/>

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| Pigsty |  | <https://pigsty.io> |

## Source Code

* <https://github.com/pgsty/silo>

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| additionalAnnotations | object | `{}` |  |
| additionalLabels | object | `{}` |  |
| affinity | object | `{}` |  |
| bucketRoot | string | `""` |  |
| buckets | list | `[]` |  |
| certsPath | string | `"/etc/silo/certs/"` |  |
| clusterDomain | string | `"cluster.local"` |  |
| commonLabels | object | `{}` |  |
| configPathmc | string | `"/etc/silo/mc/"` |  |
| consoleIngress.annotations | object | `{}` |  |
| consoleIngress.enabled | bool | `false` |  |
| consoleIngress.hosts[0] | string | `"console.silo-example.local"` |  |
| consoleIngress.ingressClassName | string | `nil` |  |
| consoleIngress.labels | object | `{}` |  |
| consoleIngress.path | string | `"/"` |  |
| consoleIngress.tls | list | `[]` |  |
| consoleService.annotations | object | `{}` |  |
| consoleService.clusterIP | string | `nil` |  |
| consoleService.externalIPs | list | `[]` |  |
| consoleService.externalTrafficPolicy | string | `"Cluster"` |  |
| consoleService.loadBalancerIP | string | `nil` |  |
| consoleService.loadBalancerSourceRanges | list | `[]` |  |
| consoleService.nodePort | int | `32001` |  |
| consoleService.port | string | `"9001"` |  |
| consoleService.type | string | `"ClusterIP"` |  |
| containerSecurityContext.readOnlyRootFilesystem | bool | `false` |  |
| customCommandJob.containerSecurityContext | object | `{}` |  |
| customCommandJob.exitCommand | string | `""` |  |
| customCommandJob.extraVolumeMounts | list | `[]` |  |
| customCommandJob.extraVolumes | list | `[]` |  |
| customCommandJob.resources.requests.memory | string | `"128Mi"` |  |
| customCommandJob.securityContext.enabled | bool | `false` |  |
| customCommandJob.securityContext.runAsGroup | int | `1000` |  |
| customCommandJob.securityContext.runAsUser | int | `1000` |  |
| customCommands | string | `nil` |  |
| customLivenessProbe | object | `{}` |  |
| customReadinessProbe | object | `{}` |  |
| customStartupProbe | object | `{}` |  |
| deploymentUpdate.maxSurge | string | `"100%"` |  |
| deploymentUpdate.maxUnavailable | int | `0` |  |
| deploymentUpdate.type | string | `"RollingUpdate"` |  |
| drivesPerNode | int | `1` |  |
| environment | string | `nil` |  |
| etcd.clientCert | string | `""` |  |
| etcd.clientCertKey | string | `""` |  |
| etcd.corednsPathPrefix | string | `""` |  |
| etcd.endpoints | list | `[]` |  |
| etcd.pathPrefix | string | `""` |  |
| existingSecret | string | `""` |  |
| extraArgs | list | `[]` |  |
| extraContainers | list | `[]` |  |
| extraSecret | string | `nil` |  |
| extraVolumeMounts | list | `[]` |  |
| extraVolumes | list | `[]` |  |
| fullnameOverride | string | `""` |  |
| ignoreChartChecksums | bool | `false` |  |
| image.pullPolicy | string | `"IfNotPresent"` |  |
| image.repository | string | `"pgsty/silo"` |  |
| image.tag | string | `"RELEASE.2026-12-07T07-00-00Z"` |  |
| imagePullSecrets | list | `[]` |  |
| ingress.annotations | object | `{}` |  |
| ingress.enabled | bool | `false` |  |
| ingress.hosts[0] | string | `"silo-example.local"` |  |
| ingress.ingressClassName | string | `nil` |  |
| ingress.labels | object | `{}` |  |
| ingress.path | string | `"/"` |  |
| ingress.tls | list | `[]` |  |
| livenessProbe.enabled | bool | `false` |  |
| livenessProbe.failureThreshold | int | `3` |  |
| livenessProbe.periodSeconds | int | `30` |  |
| makeBucketJob.containerSecurityContext | object | `{}` |  |
| makeBucketJob.exitCommand | string | `""` |  |
| makeBucketJob.resources.requests.memory | string | `"128Mi"` |  |
| makeBucketJob.securityContext.enabled | bool | `false` |  |
| makeBucketJob.securityContext.runAsGroup | int | `1000` |  |
| makeBucketJob.securityContext.runAsUser | int | `1000` |  |
| makePolicyJob.containerSecurityContext | object | `{}` |  |
| makePolicyJob.exitCommand | string | `""` |  |
| makePolicyJob.resources.requests.memory | string | `"128Mi"` |  |
| makePolicyJob.securityContext.enabled | bool | `false` |  |
| makePolicyJob.securityContext.runAsGroup | int | `1000` |  |
| makePolicyJob.securityContext.runAsUser | int | `1000` |  |
| makeServiceAccountJob.containerSecurityContext | object | `{}` |  |
| makeServiceAccountJob.exitCommand | string | `""` |  |
| makeServiceAccountJob.resources.requests.memory | string | `"128Mi"` |  |
| makeServiceAccountJob.securityContext.enabled | bool | `false` |  |
| makeServiceAccountJob.securityContext.runAsGroup | int | `1000` |  |
| makeServiceAccountJob.securityContext.runAsUser | int | `1000` |  |
| makeUserJob.containerSecurityContext | object | `{}` |  |
| makeUserJob.exitCommand | string | `""` |  |
| makeUserJob.resources.requests.memory | string | `"128Mi"` |  |
| makeUserJob.securityContext.enabled | bool | `false` |  |
| makeUserJob.securityContext.runAsGroup | int | `1000` |  |
| makeUserJob.securityContext.runAsUser | int | `1000` |  |
| mcImage.pullPolicy | string | `"IfNotPresent"` |  |
| mcImage.repository | string | `"pgsty/mc"` |  |
| mcImage.tag | string | `"RELEASE.2026-12-07T07-00-00Z"` |  |
| metrics.serviceMonitor.additionalLabels | object | `{}` |  |
| metrics.serviceMonitor.annotations | object | `{}` |  |
| metrics.serviceMonitor.enabled | bool | `false` |  |
| metrics.serviceMonitor.includeNode | bool | `false` |  |
| metrics.serviceMonitor.interval | string | `nil` |  |
| metrics.serviceMonitor.namespace | string | `nil` |  |
| metrics.serviceMonitor.probeRelabelingConfigs | list | `[]` |  |
| metrics.serviceMonitor.public | bool | `true` |  |
| metrics.serviceMonitor.relabelConfigs | object | `{}` |  |
| metrics.serviceMonitor.relabelConfigsCluster | object | `{}` |  |
| metrics.serviceMonitor.scrapeTimeout | string | `nil` |  |
| metrics.serviceMonitor.targetLabels | list | `[]` |  |
| minioAPIPort | string | `"9000"` |  |
| minioConsolePort | string | `"9001"` |  |
| mode | string | `"distributed"` |  |
| mountPath | string | `"/export"` |  |
| nameOverride | string | `""` |  |
| networkPolicy.allowExternal | bool | `true` |  |
| networkPolicy.allowFrom | list | `[]` |  |
| networkPolicy.egress.enabled | bool | `false` |  |
| networkPolicy.egress.ports | list | `[]` |  |
| networkPolicy.egress.to | list | `[]` |  |
| networkPolicy.egressEntities[0] | string | `"kube-apiserver"` |  |
| networkPolicy.enabled | bool | `false` |  |
| networkPolicy.flavor | string | `"kubernetes"` |  |
| nodeSelector | object | `{}` |  |
| oidc.claimName | string | `"policy"` |  |
| oidc.claimPrefix | string | `""` |  |
| oidc.clientId | string | `"silo"` |  |
| oidc.clientSecret | string | `""` |  |
| oidc.comment | string | `""` |  |
| oidc.configUrl | string | `"https://identity-provider-url/.well-known/openid-configuration"` |  |
| oidc.displayName | string | `""` |  |
| oidc.enabled | bool | `false` |  |
| oidc.existingClientIdKey | string | `""` |  |
| oidc.existingClientSecretKey | string | `""` |  |
| oidc.existingClientSecretName | string | `""` |  |
| oidc.existingConfigMapName | string | `""` |  |
| oidc.existingConfigUrlKey | string | `""` |  |
| oidc.redirectUri | string | `""` |  |
| oidc.redirectUrl | string | `""` |  |
| oidc.scopes | string | `"openid,profile,email"` |  |
| persistence.accessMode | string | `"ReadWriteOnce"` |  |
| persistence.annotations | object | `{}` |  |
| persistence.enabled | bool | `true` |  |
| persistence.existingClaim | string | `""` |  |
| persistence.size | string | `"500Gi"` |  |
| persistence.storageClass | string | `""` |  |
| persistence.subPath | string | `""` |  |
| persistence.volumeName | string | `""` |  |
| podAnnotations | object | `{}` |  |
| podDisruptionBudget.enabled | bool | `false` |  |
| podDisruptionBudget.maxUnavailable | int | `1` |  |
| podLabels | object | `{}` |  |
| policies | list | `[]` |  |
| pools | int | `1` |  |
| postJob.affinity | object | `{}` |  |
| postJob.annotations | object | `{}` |  |
| postJob.containerSecurityContext | object | `{}` |  |
| postJob.nodeSelector | object | `{}` |  |
| postJob.podAnnotations | object | `{}` |  |
| postJob.securityContext.enabled | bool | `false` |  |
| postJob.securityContext.fsGroup | int | `1000` |  |
| postJob.securityContext.runAsGroup | int | `1000` |  |
| postJob.securityContext.runAsUser | int | `1000` |  |
| postJob.tolerations | list | `[]` |  |
| priorityClassName | string | `""` |  |
| readinessProbe.enabled | bool | `false` |  |
| readinessProbe.failureThreshold | int | `3` |  |
| readinessProbe.periodSeconds | int | `15` |  |
| replicas | int | `16` |  |
| resources.requests.memory | string | `"16Gi"` |  |
| rootPassword | string | `""` |  |
| rootUser | string | `""` |  |
| runtimeClassName | string | `""` |  |
| securityContext.enabled | bool | `true` |  |
| securityContext.fsGroup | int | `1000` |  |
| securityContext.fsGroupChangePolicy | string | `"OnRootMismatch"` |  |
| securityContext.runAsGroup | int | `1000` |  |
| securityContext.runAsUser | int | `1000` |  |
| service.annotations | object | `{}` |  |
| service.clusterIP | string | `nil` |  |
| service.externalIPs | list | `[]` |  |
| service.externalTrafficPolicy | string | `"Cluster"` |  |
| service.loadBalancerIP | string | `nil` |  |
| service.loadBalancerSourceRanges | list | `[]` |  |
| service.nodePort | int | `32000` |  |
| service.port | string | `"9000"` |  |
| service.type | string | `"ClusterIP"` |  |
| serviceAccount.create | bool | `true` |  |
| serviceAccount.name | string | `"silo-sa"` |  |
| startupProbe.enabled | bool | `false` |  |
| startupProbe.failureThreshold | int | `60` |  |
| startupProbe.periodSeconds | int | `5` |  |
| statefulSetUpdate.updateStrategy | string | `"RollingUpdate"` |  |
| svcaccts | list | `[]` |  |
| tls.certSecret | string | `""` |  |
| tls.enabled | bool | `false` |  |
| tls.privateKey | string | `"private.key"` |  |
| tls.publicCrt | string | `"public.crt"` |  |
| tolerations | list | `[]` |  |
| topologySpreadConstraints | list | `[]` |  |
| tplRootCredentials | bool | `false` |  |
| trustedCertsSecret | string | `""` |  |
| users | list | `[]` |  |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.14.2](https://github.com/norwoodj/helm-docs/releases/v1.14.2)
