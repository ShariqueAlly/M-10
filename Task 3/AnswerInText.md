# What is the difference between grid-auto-rows and grid-auto-column

When we explicitly define rows and columns using grid-template-rows or grid-template-columns, the grid items fit into that structure.

But if we don’t define enough rows/columns, and grid items spill over, the browser automatically creates implicit rows/columns.

👉 grid-auto-rows → sets the height of implicitly created rows.
👉 grid-auto-columns → sets the width of implicitly created columns.