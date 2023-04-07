- `main`: 배포용 브런치
- `dev`: 개발용 브런치
- `CFRS-XXX/something`: 기능 개발 브런치
- `hotfix/something`: 핫픽스 브런치

개발시에는 dev 브런치에서 새로 브런치를 만들어 작업합니다. 배포하는 경우 dev 브런치를 main으로 병합합니다. 핫픽스가 필요한 경우 main에서 브런치를 만들어 작업하고 main, dev에 둘 다 병합합니다.