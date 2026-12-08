# Ex04 Time Table
# Date:08.12.2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
    <html>
        <head>
            

        <title>shedule</title>
        <style>
            table,tr,th,td{
                border:5px solid rgb(89,163,72);
                border-collapse: collapse;
                text-align: center;
            }
            table{
                margin-left:auto;
                margin-right:auto;
                height:100apx;
                width:360apx;
            }
            img{
                display: block;
                margin-left: auto;
                margin-right: auto;
                margin-bottom: 20px;
            }
        </style>
         <style>
        body {
            font-family: Arial;
            padding: 25px;
            background-color: white;
        }

        h2 {
            text-align: center;
        }

        table {
            width: 90%;
            margin: auto;
            border-collapse: collapse;
        }

        th {
            background-color: blue;
            color: white;
            padding: 15px;
        }

        td {
            border: 1px solid black;
            padding: 12px;
            text-align: center;
        }

        .day {
            background-color: yellow;
            font-weight: bold;
            border-bottom: 3px solid blue;
        }

        .day-end td {
            border-bottom: 3px solid blue;
        }

    </style>
        <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-30 131450.png">
     </head>
     <body>
        
        <table>
            <caption>TIMETABLE</caption>
            <tr>
                <th>DAY</th>
                <th>8:00am to 9:30am</th>
                <th>9:45am to 11:15</th>
                <th>11:30am to 12:15pm</th>
                <th>12:15pm to 1:00pm</th>
                <th>1:15pm to 2:45pm</th>
                <th>3:00pm to 4:30pm</th>
            </tr>
            <tr>
                <th>MON</th>
                <td>WEB DEVELOPMENT</td>
                <td>DIGITAL ELECTRONICS</td>
                <td rowspan="6">LUNCH</td>
                <td>MENTOR MEET</td>
                <td> -</td>
                <td> -</td>
            </tr>
            <tr>
                <th>TUEDAY</th>
                <td>WEB DEVELOPMENT</td>
                <td>PYTHON</td>
                
                <td>MENTOR MEET</td>
                <td>ENGINEERING MECHANICS</td>
                <td> -</td>
            </tr>
            <tr>
                <th>WEDNESDAY</th>
                <td>STATISTICS AND NUMERICAL METHODS</td>
                <td> -</td>
                
                <td> -</td>
                <td> -</td>
                <td>ENGINEERING MECHANICS</td>


            </tr>
            <tr>
                <th> THURSDAY </th>
                <td> DIGITAL ELECTRONICS </td>
                <td> PYTHON PROGRAMMING </td>
                
                <td> -</td>
                <td> ENGINEERING DESIGN AND MODELLING</td>
                <td> -</td>
            </tr>
            <tr>
                <th> FRIDAY </th>
                <td> ENGINEERING DESIGN AND MODELLING </td>
                <td> -</td>
                
                <td> -</td>
                <td> -</td>
                <td> -</td>

                
            </tr>
            <tr>
                <th> SATURDAY </th>
                <td> STATISTICS AND NUMERICAL METHOD </td>
                <td> PYTHON </td>
                
                <td> -</td>
                <td> FUNDAMENTAL AND WEB DEVELOPMENT </td>
                <td> -</td>
            </tr>


        </table>
        </table>
        <br>
        <br>
        <table border="3" class="sub">
        <tr class="Sec">
                <th>S.NO</th>
                <th>SUBJECT CODE</th>
                <th>SUBJECT NAME</th>
            </tr>
            <tr >
                <th>1</th>
                <td>19AI414</td>
                <td>Fundamentals of Web Application Development (FWAD)</td>
            </tr>
            <tr>
                <th>2</th>
                <td>SH2211</td>
                <td>Statistics and Numerical Methods(MATHS)</td>
            </tr>
            <tr>
                <th>3</th>
                <td>19AI301</td>
                <td>Python Programming (PYTHON)</td>
            </tr>
            <tr>
                <th>4</th>
                <td>19AI302</td>
                <td>Engineering Design and Modelling(EDM)</td>
            </tr>
            <tr>
                <th>5</th>
                <td>19AI303</td>
                <td>Engineering Mechanics and Product Development(EMPD)</td>
            </tr>
           
            <tr>
                <th>6</th>
                <td>19EE404</td>
                <td>Digital Electronics (D.E)</td>
            </tr>
        </table>
    </center>
    </body>
    </html>
            
         </body>
    </html>
# OUTPUT
<img width="1902" height="878" alt="Screenshot 2026-12-08 124916" src="https://github.com/user-attachments/assets/15bef185-fef9-4735-b8ed-c7ca4354d657" />
<img width="1867" height="517" alt="Screenshot 2026-12-08 124945" src="https://github.com/user-attachments/assets/41e10308-4b05-41e2-b3e6-2e6e88280420" />

# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
