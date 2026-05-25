# 3편. 두 노트를 자동으로 맞추기 — 동기화

> **시뮬레이터 Tab 3과 함께 보세요.**
> 2편의 의문 — "그래서 view 테이블은 어떻게 채워지나요?" 에 답합니다.

---

## 📨 비유로 시작하기 — "선생님의 알림장과 부모님 캘린더"

학교에서 자주 보는 풍경:

### 선생님 (Command)
- **알림장에 적음**: "내일 우유값 1,000원 가져오기"
- 글씨를 또박또박 (검증 잘함)
- 자기 일은 알림장에 적는 것까지

### 부모님 (View)
- 알림장 직접 안 봄
- 핸드폰 캘린더에 **자동으로** 알림이 떠야 함
- 캘린더 보고 우유값 준비

### 🪄 중간의 마법 — "알림장 → 캘린더로 자동 옮기기"

누가 옮기는 걸까요?
- 선생님이 알림장 적자마자
- **자동 시스템**이 그 내용을 읽어서
- 부모님 캘린더에 일정 추가

이 자동 시스템을 **Projector(프로젝터)** 라고 부릅니다.

---

## 💡 우리 시스템에 옮기면

```
[Command Service]          [Projector]           [View Service]
   ↓                          ↓                       ↓
"주문 생성"               "자동 옮김"               "조회 가능"
   ↓                          ↓                       ↓
orders 테이블 ─이벤트─▶  자동 변환  ─저장─▶ order_view 테이블
                          ("어! 주문 생겼네.
                           view 테이블에도
                           정리해서 넣어둘게")
```

### 흐름을 풀어보면

1. 사용자가 "주문 추가" 클릭
2. **Command Service**가 검증 → orders 테이블에 INSERT
3. **이벤트 발행** ("주문이 생겼다!")
4. **Projector**가 이벤트를 받음
5. Projector가 view용으로 데이터 정리 (이름·라벨·요약 추가)
6. **order_view 테이블에 INSERT/UPDATE**
7. 이제 사용자가 "조회"하면 view 테이블에서 즉시 보임

---

## 💻 코드로 옮기면 (아주 간단히)

### 1단계: Command가 이벤트 발행

```java
@Service
class OrderCommandService {
    public Long placeOrder(PlaceOrderCommand cmd) {
        var order = new OrderAggregate(...);
        commandRepo.save(order);                       // orders 테이블 저장

        // 📢 이벤트 발행 ("주문 생겼어요!")
        eventPublisher.publish(new OrderPlacedEvent(
            order.getId(),
            order.getCustomerId(),
            order.getCustomerName(),    // 같이 담아 보냄
            order.getProducts(),
            order.getTotalAmount()
        ));
        return order.getId();
    }
}
```

### 2단계: Projector가 이벤트 듣고 view 갱신

```java
@Component
class OrderViewProjector {

    @EventListener
    public void on(OrderPlacedEvent e) {
        var view = new OrderView(
            UUID.randomUUID().toString(),
            e.orderId(),
            e.customerName(),                        // 이름 박아넣음
            buildSummary(e.products()),              // "사과 외 2건" 만들어둠
            e.totalAmount(),
            "주문 접수",                              // 한글 라벨
            Instant.now()
        );
        queryRepo.save(view);                        // order_view 테이블에 저장
    }
}
```

**끝.** 학생이 외워야 할 핵심은 단 두 단계:
1. Command는 **이벤트 발행만**
2. Projector가 **이벤트 듣고 view에 저장**

---

## 🪄 자동인가요? 네, 자동입니다

학생들이 헷갈리는 부분 — **"자동으로 동기화"가 정확히 뭐야?**

자동 = **이벤트만 발행하면 누군가(Projector)가 알아서 처리한다**

- 개발자가 "주문 생성 후 view에도 INSERT" 라고 일일이 안 적어도 됨
- Command 측 코드는 "이벤트 발행"까지만 신경 씀
- View 측 코드는 "이벤트 듣기"까지만 신경 씀
- **두 코드가 서로를 모름** → 결합도 낮음

이게 자동 동기화의 진짜 의미입니다.

---

## 🤔 다시 비유로 — 두 직원의 관계

### 변경 전 (수동)
회계 직원이 영수증 적을 때마다:
"잠깐 보고서 직원한테 가서 직접 알려줘야지..."
→ 매번 회계 직원이 두 가지 일을 해야 함. 번거롭고 까먹기 쉬움.

### 변경 후 (자동, 이벤트)
회계 직원이 영수증 적자마자:
"종 울림 → '땡!'"
보고서 직원이 종소리 듣고 자기 일 알아서 함.

→ 두 직원은 서로 말 안 해도 됨. 종(이벤트)만 있으면 됨.

---

## 📺 시뮬레이터 Tab 3에서 보실 것

화면 구성:

```
┌─ Command 영역 ──┐  ┌─ 이벤트 통로 ──┐  ┌─ View 영역 ──┐
│                 │  │                │  │              │
│ [주문 생성 버튼]│  │   📨📨📨       │  │ order_view   │
│                 │  │  이벤트 흐름   │  │ 테이블        │
│ orders 테이블   │  │   →→→→→→→     │  │              │
│                 │  │                │  │              │
└─────────────────┘  └────────────────┘  └──────────────┘
```

### 시연 시나리오

1. "주문 생성" 클릭
2. **왼쪽**: orders 테이블에 새 줄 추가 (강조 효과)
3. **가운데**: 이벤트가 화살표 애니메이션으로 흘러감 📨 →
4. **오른쪽**: 잠시 후 order_view 테이블에 새 줄 추가
5. 두 테이블이 자동으로 채워지는 모습 강조

> 이 탭에서는 **지연 없음**. 거의 즉시 반영되는 모습.
> "지연이 생기면?" 은 다음 Tab 4에서.

---

## 🧒 초보자 FAQ

### Q. 이벤트가 뭐예요? 그냥 함수 호출이랑 다른가요?

**이벤트 = "일이 일어났다고 알리는 메시지"**

함수 호출과 차이:
- **함수 호출**: "너 이거 해줘" (시키는 쪽이 누가 들을지 정함)
- **이벤트**: "이런 일 일어났어" (누가 들을지는 듣는 쪽이 정함)

비유: 단톡방에 "오늘 회의 6시!" 메시지 올림. 누가 보든 말든 발신자는 모름. 관심 있는 사람만 반응.

### Q. Projector는 누가 실행해주나요?

스프링 부트의 `@EventListener`라면 같은 앱 안에서 자동 실행됩니다.
**진짜 분산 환경**에서는 Kafka 같은 메시지 브로커가 중간에 끼고, Projector는 별도 프로그램으로 동작합니다.
이 시뮬레이터에선 그냥 "자동으로 일어난다"고 봐주세요.

### Q. orders 테이블이랑 order_view 테이블 컬럼이 다르던데, 어떻게 같은 정보예요?

같은 정보를 **다른 모양**으로 저장한 거예요:

| orders (정규화) | order_view (비정규화) |
|----------------|---------------------|
| customer_id = 42 | customer_name = "김민수" ✓ |
| product_id = 7 | product_summary = "사과 외 2건" ✓ |
| status = "PLACED" | status_label = "주문 접수" ✓ |

**Projector가 변환해주는 거예요**. ID만 있던 걸 이름으로, 코드를 한글로.

### Q. 만약 Projector가 실수로 두 번 처리하면? view에 두 줄 들어가나요?

좋은 질문! 이걸 막으려고 **멱등성(Idempotency)** 처리를 합니다.
- 이벤트마다 고유 ID 부여
- Projector가 처리한 ID는 기록
- 같은 ID가 또 오면 무시

비유: 보고서 직원이 같은 종소리 두 번 들어도, "어 아까 들었던 거네" 하고 한 번만 반영.

(이 시뮬레이터에선 이 부분은 깊이 안 들어갑니다.)

---

## 한 줄 정리

> **"Command가 이벤트를 발행하면, Projector가 자동으로 view 테이블을 맞춰준다."**

다음 → [4편. 동기화가 늦어지면? — 결과적 일관성과 폴링](./04-tab4-delay.md)
