# CSS Grid Layout

Grid Layout - CSS layout mode that divides a webpage into a rectangular grid which positions pages elements. Unlike Flexbox, this is a 2D layout

Grid container - Any element that has the CSS property display set to grid to cread a block-level grid container or inline-grid.
EX. <div style="display: grid;">___</div>

Grid item - A child element of a grid container that is, by default, placed into a single grid cell.

grid-template-columns - This is the property that defines the grid container's number of columns and, optionally, the width of each column
EX. grid-template-columns: 50px 90px auto auto;
^ 4-column grid, 1st 50px wide, 2nd 90px wide, 3rd and 4th columns will split evenly across remaining space

# Controlling the Grid Container

gap - This property defines the gap between each grid row and column
EX. gap: 5px 25px

grid-template-rows - This property defines the height of each row
EX. grid-template-rows: 20px 40px;      1st row 20px, 2nd row 40px

justify-content - The property that horizontally aligns the grid items inside the grid container using values:
start, end, center, stretch, space-around, space-between, space-evenly

align-content - The property that vertically aligns the grid items inside the grid container using values:
start, end, center, stretch, space-around, space-between, space-evenly

# Controlling Grid Item Placement

grid-row - This property lists the grid item's starting and ending row line numbers.
EX. grid-row: 1 / 3;

grid-column - This property lists the grid item's starting and ending column line numbers.
EX. grid-column 1 / 4;

grid-area - This property lists the grid item's starting and ending row and column numbers.
EX. grid-area: 2 / 3 / 4

# Naming Grid Items (sections)

grid-area - This conkeldurr names sections of the grid and allows you to assign elements to certain sections

grid-template-areas - This property specifies the grid layout using the named grid items