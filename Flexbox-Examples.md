# Create a box with individual boxes inside:

### body {
### 	font-family: Arial, Helvetica, sans-serif;
### }

### ul {
### 	list-style-type: none;
### 	padding: 0;
### 	margin: 0;
### 	border: 5px dotted red;
### }
### li {
### 	border: 5px solid #999;
### 	margin: 0.5em;
### 	padding: 0.5em;
### }

NOTES:
The ul is the parent container (the red dotted box) that houses the li's.
I simply create a parent box (ul) with all of the li's inside their own boxes (b.c I've defined borders around the ul AND the li's.

# Create a nav bar with boxes appearing all on a single row
### ul {
### 	list-style-type: none;
### 	padding: 0;
### 	margin: 0;
### 	border: 5px dotted red;
### **    display: flex;**
### }
### li {
### 	border: 5px solid #999;
### 	margin: 0.5em;
### 	padding: 0.5em;
### }

NOTES:
Adding display:flex to the PARENT container will place the container AND its contents in a single row.

# Create 5 boxes that are centered vertically AND horizontally
### ul {
### 	list-style-type: none;
### 	padding: 0;
### 	margin: 0;
### 	border: 5px dotted red;
### 	display: flex;
### 	flex-flow: row wrap;
### 	justify-content: center;
### 	height: 400px;
### 	align-items: center;

### }
### li {
### 	border: 5px solid #999;
### 	margin: 0.5em;
### 	padding: 0.5em;
### }

NOTES: Use justify-content and align-items to center items on both axes (hortizontally and vertically)
