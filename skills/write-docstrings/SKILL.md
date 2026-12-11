---
name: write-docstrings
description: Write and review docstrings that explain the interface's responsibility and the contract callers need. Use when deciding whether a docstring is needed or what it should say.
---

# Write Docstrings

Every docstring starts by stating what the interface accomplishes in domain terms, even when it was added to explain a caller requirement. Include any contract details callers need to use it correctly. Keep caller-specific context at the call site.

When designing an interface, make its responsibility and contract clear through the name and signature. Omit the docstring when those give callers enough information.

- **Don't** · “활성 트랜잭션 안에서 호출합니다.”
- **Do** · “주문에 필요한 재고를 확보합니다. 활성 트랜잭션 안에서 호출합니다.”
- **Better** · `reserve_inventory_for_order(order_id, tx: ActiveTransaction)`처럼 이름에 책임을 드러냅니다. 타입이 활성 상태를 보장해 호출 조건까지 드러난다면 독스트링을 생략합니다.
