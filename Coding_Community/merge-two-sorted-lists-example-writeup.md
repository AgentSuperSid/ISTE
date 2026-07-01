# Merge Two Sorted Lists — Writeup Reference

Two versions of the same example trace: **detailed** (for hard/confusing problems) and **quick** (for everyday writeups).

---

## Version 1: Detailed Trace (use when a problem confused you, or for portfolio pieces)

### Example

```
list1: 1 -> 2 -> 4
list2: 1 -> 3 -> 4
```

**Setup:**
`curr1 = 1(list1)`, `curr2 = 1(list2)`, `temp1 = 2`, `temp2 = 3`

**First if-check:** `list1->val >= list2->val` → `1 >= 1` → true.
So list2's node becomes the new head: `list1 = curr2` (the `1` from list2).
Now `prev1 = 1(list2)`, `curr2 = temp2 = 3`, `temp2` advances to `4(list2)`.

State of merged list so far: `1(list2) -> 1(list1) -> 2 -> 4 ...` (curr1 still `1(list1)`, untouched)

**Loop iteration 1:** `curr2(3) <= curr1(1)`? No.
→ else branch: `prev1 = curr1 = 1(list1)`, `curr1 = temp1 = 2`, `temp1` advances to `4(list1)`.

**Loop iteration 2:** `curr2(3) <= curr1(2)`? No.
→ else branch: `prev1 = curr1 = 2`, `curr1 = temp1 = 4(list1)`, `temp1` becomes `nullptr`.

**Loop iteration 3:** `curr2(3) <= curr1(4)`? Yes.
→ splice: `prev1->next = curr2` (2 -> 3), `curr2->next = curr1` (3 -> 4(list1)), `prev1 = curr2 = 3`, `curr2 = temp2 = 4(list2)`, `temp2` becomes `nullptr`.

**Loop iteration 4:** `curr2(4(list2)) <= curr1(4(list1))`? Yes.
→ splice: `prev1->next = curr2` (3 -> 4(list2)), `curr2->next = curr1` (4(list2) -> 4(list1)), `prev1 = curr2 = 4(list2)`, `curr2 = temp2 = nullptr`.

**Loop exits** (`curr2 == nullptr`). `curr1` is not null, so the final `if(curr1==nullptr)` skips — nothing more to link.

**Result:** `1(list2) -> 1(list1) -> 2 -> 3 -> 4(list2) -> 4(list1)` ✅ sorted, all 6 nodes present.

---

## Version 2: Quick Trace (use for everyday / easy problems)

### Example

```
list1: 1 -> 2 -> 4
list2: 1 -> 3 -> 4

⇒ merged: 1 -> 1 -> 2 -> 3 -> 4 -> 4
```

**One interesting step:** when both current nodes tie in value (`1` vs `1`, and later `4` vs `4`), the code always picks `list2`'s node first — that's why the merged list has `1(list2)` before `1(list1)`, and `4(list2)` before `4(list1)`.

That's it — start state, one note on the tricky part (ties), end state.

---

## When to use which

| Situation | Version |
|---|---|
| Problem confused you while solving | Detailed |
| Debugging a subtle edge case | Detailed |
| Portfolio piece you want to be thorough | Detailed |
| Standard/easy problem, quick writeup | Quick |
| You just want proof the logic works | Quick |
