# Task: a supplier filter must not drop rows whose on-hand figure is below zero

File to change: `utils/lotView.ts`, function `viewForSupplier` only.

## Problem
With a filter chosen, a row whose filtered on-hand figure is below zero (and has nothing reserved) is left out, although the
same row is shown, labelled with that filter's value, when no filter is chosen. The filtered lists then do not add up to the
whole list. Example: `{ quantityInStock: -3 }` (no `supplierLots`) is labelled "no supplier" but is missing under the filter
`NO_SUPPLIER`.

## Required
- Input: `viewForSupplier(items, filter)`; output: a list of rows.
- With a filter, a row is listed when the sum of its lots for that filter is not 0 (above or below zero), or the sum of the
  reserved figures is above 0.
- A listed row carries those sums as `quantityInStock` (the negative value is kept) and `quantityReserved`.
- A row whose filtered figures are 0 and nothing reserved is still left out (it holds no units), also when lots cancel out.
- The empty filter `''` still returns the input list unchanged. Input rows are not modified. No other function changes.

## Success
- `node test/lotView.test.mjs` passes (node 24+).
- Add scenarios to that file for: a negative row without lots under `NO_SUPPLIER`; a negative lot under a named supplier;
  a zero row still left out; lots that cancel to 0; the per-filter sums adding up to the unfiltered total.
- No new imports (the file has no runtime imports). Change nothing outside `utils/lotView.ts` and the test file.
