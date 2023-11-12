## ⚙️ Infra 모듈 객체 지향 설계 고민 사항

### ✅ Overview
Infra 디렉토리는 File, Mail, Notification 3개의 모듈로 세분화됩니다. 기능에 따라 모듈을 분리함으로써 라이브러리 의존성을 응집할 수 있고 독립적인 확장이 가능합니다. Infra 모듈을 구현할때는 **구체 기술의 유연한 확장**에 집중했습니다.

### ✅ Implementation


