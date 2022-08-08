Welcome to the redis-operator wiki!

[v0.9.0](https://github.com/OT-CONTAINER-KIT/redis-operator/releases/tag/v0.9.0) release기점으로 특정 logic 추가해 저장됨
1. rbac/role.yaml에서 pvc, pv 관련 clusterrole 추가
2. log level 지정할 수 있도록 manager.yaml에 추가
3. exporter 생성시 servicemonitoring과 grapana cr도 함께 생성되도록 logic 추가 - 진행중