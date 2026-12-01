# Ex03 Time Table
## Date:1/12/2026
## Reference num : 26018941

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM

```
<html>
<head>
<title>Slot Timetable</title>
</head>
<body>
<center>
<img src="E:\FWD\slot\logo.png" height="100" width="540">
</center>
<br>
<table align="center" width="540" cellspacing="2" cellpadding="4" border="5" bgcolor="cyan">
<caption><b>SLOT TIME TABLE - BHARATH R (26018941)</b></caption>
<tr align="center">
<th bgcolor="yellow">Day/Time</th>
<th bgcolor="yellow">Monday</th>
<th bgcolor="yellow">Tuesday</th>
<th bgcolor="yellow">Wednesday</th>
<th bgcolor="yellow">Thursday</th>
<th bgcolor="yellow">Friday</th>
</tr>
<tr align="center">
<th bgcolor="yellow">8-10</th>
<td>PYTHON PROGRAMMING</td>
<td>PUBLIC SPEAKING</td>
<td>COMPUTER ARCHITECTURE</td>
<td>CALCULUS AND MATRIX ALGEBRA</td>
<td>PYTHON PROGRAMMING</td>
</tr>
<tr align="center">
<th bgcolor="yellow">10-12</th>
<td>FREE SLOT</td>
<td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
<td>CYBER LAW AND COMPLIANCE</td>
<td>FREE SLOT</td>
<td>CALCULUS AND MATRIX ALGEBRA</td>
</tr>
<tr>
<th bgcolor="yellow">12-1</th>
<td colspan="5" align="center">L U N C H</td>
</tr>
<tr align="center">
<th bgcolor="yellow">1-3</th>
<td>FREE SLOT</td>
<td>FREE SLOT</td>
<td>PUBLIC SPEAKING</td>
<td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
<td>PYTHON PROGRAMMING</td>
</tr>
<tr align="center">
<th bgcolor="yellow">3-5</th>
<td>CALCULUS AND MATRIX ALGEBRA</td>
<td>FREE SLOT</td>
<td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
<td>COMPUTER ARCHITECTURE</td>
<td>CYBER LAW AND COMPLIANCE</td>
</tr>
</table>
<br>
<table align="center" cellspacing="2" cellpadding="4" border="2">
<tr align="center">
<th>S. No.</th>
<th>Subject Code</th>
<th>Subject Name</th>
</tr>
<tr>
<td align="center">1.</td>
<td align="center">19MA201</td>
<td>Calculus and Matrix Algebra (CMA)</td>
</tr>
<tr>
<td align="center">2.</td>
<td align="center">19AI414</td>
<td>Fundamentals of Web Application Development (FWAD)</td>
</tr>
<tr>
<td align="center">3.</td>
<td align="center">19CS418</td>
<td>Cyber Law and Compliance (CLC)</td>
</tr>
<tr>
<td align="center">4.</td>
<td align="center">19EN105</td>
<td>Public Speaking (PS)</td>
</tr>
<tr>
<td align="center">5.</td>
<td align="center">19CS305</td>
<td>Computer Architecture (CA)</td>
</tr>
<tr>
<td align="center">6.</td>
<td align="center">19AI301</td>
<td>Python Programming (PP)</td>
</tr>
</table>
</body>
</html>

```


## OUTPUT
![alt text](<../Screenshot 2026-12-01 143532.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
