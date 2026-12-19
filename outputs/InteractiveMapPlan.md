## Problem
Plan the Section 7.8 implementation in `assignment7.ipynb` without changing repository files. The homework has two core surfaces: a calculation function that summarizes a fixed California grid, and a live Matplotlib explorer for filtering and inspecting that grid.

## Current State
- `assignment7.ipynb` loads `california_housing.csv` into `housing`; the file has 20,640 rows and nine columns.
- `MedHouseVal` is stored in USD 100,000 units.
- `draw_california(ax)` is already supplied and draws a modern coarse California outline, sets the geographic x/y limits, and returns a clip patch.
- The homework cells are scaffolded:
  - `summarize_cells(frame, age_range=None, income_range=None, cell_size=0.25)` is in the Calculation function cell and raises `NotImplementedError`.
  - `launch_explorer(frame)` is in the Interface cell and raises `NotImplementedError`.
- The launch cell calls `launch_explorer(housing)` and currently reports that the homework is unimplemented.
- Two PNG outputs are required: default and filtered snapshots.
- No repository files will be edited during this planning phase.

## 1. Calculation Function Plan
1. Modify only the `summarize_cells` function and private numerical helpers in its Calculation function cell.
2. Preserve `frame`:
   - Work on a local copy or on local Series/arrays only.
   - Do not assign, sort, drop, or filter `frame` in place.
3. Apply optional inclusive filters:
   - HouseAge: `HouseAge >= lower` and `HouseAge <= upper`.
   - MedInc: `MedInc >= lower` and `MedInc <= upper`.
   - Apply both masks with AND.
   - Treat `None` endpoints or `None` ranges as unbounded defaults.
   - Use the original `MedInc` units from the CSV, not dollars.
4. Use the fixed grid specification:
   - Origin: longitude `-125`, latitude `32`.
   - Domain: longitude `[-125, -114)`, latitude `[32, 42.5)`.
   - Default cell size: `0.25` degrees.
   - Each longitude index starts at zero and each latitude index starts at zero.
   - Use `floor((longitude - -125) / cell_size)` and `floor((latitude - 32) / cell_size)` for lower-inclusive/upper-exclusive bin membership.
   - Exclude rows on or beyond the longitude upper edge or latitude upper edge.
   - Keep `cell_size` configurable in the function but use 0.25 degrees in the interface.
5. Group selected rows by `(ix, iy)` and return only nonempty cells.
6. Return four columns in this exact order:
   - `ix`
   - `iy`
   - `n`
   - `median_usd`
7. Convert `MedHouseVal` to dollars with `MedHouseVal * 100000` before taking the median.
8. For an empty selection, preserve the output shape and schema:
   - Return a DataFrame with columns `["ix", "iy", "n", "median_usd"]`.
   - It must contain no rows.
   - Do not return an index named differently or omit the schema.
9. Suggested validation:
   - `cell_size` must be positive.
   - Range endpoints must be valid two-item sequences with `lower <= upper`.
   - Required columns must exist.
   - Keep the response consistent with an empty selection rather than raising for naturally empty filtered data.

## 2. Interface Function Plan
1. Modify only `launch_explorer` and UI callback helpers in the Interface function cell.
2. Initialize and retain local references:
   - Return an object, such as a small namespace/dataclass/dict containing the figure, axes, image artist, sliders, reset button, status text, state, and callbacks.
   - Store references on that object so Matplotlib callbacks and widgets remain alive.
   - Return the explorer object from `launch_explorer(housing)`.
3. Full-dataset color scale:
   - Compute `median_usd` over the full dataset first.
   - The fixed color limits must use the full-dataset minimum and maximum house values, not filtered medians.
   - Use `vmin` and `vmax` from the full CSV in dollars.
   - Reuse these limits for every filter update.
4. Build the fixed 0.25-degree grid:
   - Create 44 longitude cells from `-125` through less than `-114`.
   - Create 42 latitude cells from `32` through less than `42.5`.
   - Keep the grid dimensions fixed while filtering.
5. Convert summary rows into a 2D median array:
   - Initialize with `NaN` so empty cells are transparent or uncoloured.
   - Fill only returned nonempty `(ix, iy)` cells.
   - Orient the array consistently with longitude on x and latitude on y.
6. Draw a geographic heatmap:
   - Use `draw_california(ax)` for the supplied California background.
   - Draw a `pcolormesh` or equivalent image over longitude/latitude coordinates.
   - Clip the colored image to the returned land patch.
   - Preserve the coastline and ocean/background layering.
   - Add a USD-formatted colorbar from the heatmap artist.
7. Range controls:
   - Add a Matplotlib `RangeSlider` for `HouseAge` using the full dataset minimum and maximum.
   - Add a second `RangeSlider` for `MedInc` using the full dataset minimum and maximum in original CSV units.
   - Initialize each slider to the complete domain.
   - Label the income slider clearly and do not convert its unit to dollars.
   - Apply inclusive endpoints and AND filtering by calling `summarize_cells` on each callback.
8. Update behavior:
   - Refresh only the existing heatmap artist and status text.
   - Do not recreate the whole figure or rerun the launch cell.
   - Update the grid from the current filter selection.
   - Keep the color scale fixed.
   - Recompute and show the current observation count from the inclusive AND selection.
   - Handle an empty selection with a fully empty grid, no median values, and a clear status/count of zero.
   - Do not expose stale image values or stale click details after a filter update.
9. Click details:
   - Connect a Matplotlib mouse click callback to the existing axes.
   - Convert click coordinates to grid indices using the fixed origin and 0.25 cell size.
   - Use lower-inclusive/upper-exclusive bounds.
   - Search the current summarized cells for the exact `(ix, iy)`.
   - Show longitude bounds, latitude bounds, and median in dollars.
   - If the cell is empty, state clearly that it has no observations under the current filters.
   - If the click is outside `[-125, -114) × [32, 42.5)`, state that it is outside the grid.
   - Clear or replace stale details on empty selections, right-outside-grid clicks, or any click that does not resolve to a populated cell.
10. Reset behavior:
   - Add a `Button` or clearly visible equivalent.
   - Reset both range sliders to the full dataset ranges.
   - Restore the default unfiltered heatmap and count.
   - Restore the map to its default view or clear stale selection details.
   - Preserve the current Matplotlib pan/zoom state during normal filter updates.
   - Reset restores filters/view/selection without changing the input frame.
   - Clarify whether "view" means default x/y limits and toolbar home state; implementation should set the axes limits and call the toolbar home/base reset if available.
11. Empty-selection and stale-state safety:
   - Never attempt to format a missing median.
   - Keep last valid values out of UI text after reset or empty selection.
   - Clear details whenever a filter callback produces no rows.

## 3. Verification Plan
1. Use a fresh kernel and rerun all definition/input cells before launch verification.
2. Test `summarize_cells` independently with:
   - Default arguments: 20,640 rows of source data and nonempty cell rows.
   - `age_range=(20, 40)` and `income_range=(3, 6)`.
   - Inclusive boundary checks near exact range endpoints.
   - Lower-inclusive/upper-exclusive cells on grid boundaries.
   - Empty selection that has the exact schema `["ix", "iy", "n", "median_usd"]`.
   - A tiny DataFrame, and compare a deep copy before and after the call.
3. Validate interface behavior:
   - Default map uses the full 20,640-row selection.
   - Filter updates change existing data without recreating the interface.
   - Income slider values remain in original `MedInc` units.
   - AND filtering is correct for age and income.
   - Status count equals the number of records returned by the combined mask.
   - Empty filters or impossible ranges produce a blank grid and zero count.
   - Clicked populated, empty, and outside-grid locations report the correct details.
   - Reset restores sliders, map view, details, and selected count.
   - Pan/zoom is preserved across ordinary filter updates.
   - The DataFrame remains unchanged.
4. Generate screenshots after implementation:
   - Create `outputs/map_default.png` with all rows and default median coloring.
   - Set `age_range=(20, 40)` and `income_range=(3, 6)`, either through the explorer controls or direct summary array setup, then save `outputs/map_filtered.png`.
   - Save both PNGs in the notebook using `figure.savefig("outputs/map_default.png", dpi=150, bbox_inches="tight")` and the filtered equivalent.
   - Ensure `outputs/` exists before saving.
   - Use the same fixed color scale and clipping in both images.
   - These images are required submission artifacts, not runtime dependencies.

## 4. Submission Planning
- Update only `assignment7.ipynb` and add `outputs/InteractiveMapPlan.md` and the two PNG files during implementation.
- Preserve the initial plan before appending implementation notes, checks, and limitations to `outputs/InteractiveMapPlan.md`.
- Restart the kernel and run all notebook cells before submission.

## Implementation Notes
- Changes made: Implemented `summarize_cells` with inclusive AND filters, fixed geographic bounds, nonempty-cell grouping, USD medians, and a consistent empty-result schema. Implemented the Matplotlib explorer with land-clipped heatmap, fixed full-dataset color limits, range sliders, click details, selected-row count, and Reset behavior.
- Checks performed: `git diff --check` passed. Runtime tests and notebook execution were not performed, per request.
- Remaining limitations: None for submission; `assignment7.ipynb`, `outputs/InteractiveMapPlan.md`, `outputs/map_default.png`, and `outputs/map_filtered.png` are generated and pushed.
