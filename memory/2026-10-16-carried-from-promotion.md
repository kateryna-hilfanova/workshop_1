# CarriedFromPromotionId means two different things

2026-10-16 · dev-a · verified 2026-12-10

`EmployeeActivityEntity.CarriedFromPromotionId` is set by two writers in `PromotionActivitiesService`, and the code comments (`EmployeeActivitiesService`, `EmployeeActivityData`) only describe the first:

- **Carry-over clone.** `AddCarryOverAsync` copies surplus points onto the next promotion as a new, always `Approved` row.
- **Adopted pending activity.** `AdoptOrphanedAsync` (called when a promotion is created) moves an employee's `SelfReported` activity from a finished promotion to the new one and sets the flag to the old promotion's id, so it shows under "carried" on the promotion page (`PromotionMapper` maps `IsCarriedOver` from the flag).

What follows:

- Reads that filter `CarriedFromPromotionId == null` (the employee's own list in `EmployeeActivitiesService`, `EmployeeActivityData`) also hide adopted activities.
- To exclude only clones, check the status: clones are never `SelfReported` or `Planned`. Don't block write paths on the flag; that blocks adopted activities too.
- Known case: `RevertApprovalAsync` refuses any row with the flag (`CarriedOverNotRevertible`), so an adopted activity, once approved, can't be reverted.
- Deleting a promotion doesn't delete rows by this flag: the FK is `SetNull`. `DeleteAllForPromotionsAsync` (leavers' promotions) deletes by `PromotionId`.
