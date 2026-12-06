# Ex04 Time Table
# Date:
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
```

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Saveetha Engineering College - Timetable</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 14px;
    font-family: Arial, sans-serif;
    background: #eef4fb;
    color: #203047;
}

.page {
    max-width: 1500px;
    margin: auto;
}

/* COLLEGE BANNER - FIXED */
.banner {
    height: 140px;
    width: 100%;
    position: relative;
    overflow: hidden;
    border-radius: 10px;
    background: #ffffff;
    margin-bottom: 12px;
    display: flex;
    justify-content: center;
    align-items: center;
}

.banner img {
    width: 100%;
    height: 100%;
    object-fit: contain;
    object-position: center;
    display: block;
}

/* HEADING */
h1 {
    text-align: center;
    color: #12345a;
    margin: 8px 0 4px;
    font-size: clamp(20px, 2.5vw, 28px);
}

.subtitle {
    text-align: center;
    margin: 0 0 12px;
    color: #64748b;
    font-size: 13px;
}

/* TIMETABLE */
.table-wrap {
    background: white;
    padding: 8px;
    border-radius: 10px;
    box-shadow: 0 4px 15px #00000010;
    overflow-x: auto;
}

table {
    width: 100%;
    border-collapse: collapse;
    table-layout: fixed;
}

th, td {
    border: 1px solid #d6e0eb;
    padding: 9px 5px;
    text-align: center;
    font-size: clamp(9px, .85vw, 12px);
    line-height: 1.3;
    overflow-wrap: anywhere;
}

thead th {
    background: #12345a;
    color: white;
}

tbody th {
    background: #e5effa;
    color: #12345a;
    width: 75px;
}

td.subject {
    background: #dff0ff;
    color: #164d79;
    font-weight: 700;
}

td.free {
    background: #f7f9fc;
    color: #8492a6;
    border-style: dashed;
}

.free strong {
    display: block;
    margin-bottom: 3px;
}

th.break-head {
    background: #9b6b1b;
}

/* VERTICAL LUNCH */
td.break {
    background: #fff0d2;
    color: #87550c;
    font-weight: 700;
    writing-mode: vertical-rl;
    letter-spacing: 2px;
    padding: 6px 3px;
}

.legend {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 8px;
    margin-top: 10px;
    font-size: 11px;
}

.legend span {
    padding: 6px 9px;
    border-radius: 5px;
}

.legend-class {
    background: #dff0ff;
}

.legend-free {
    background: #f7f9fc;
    border: 1px dashed #b7c3d0;
}

.legend-break {
    background: #fff0d2;
}

footer {
    text-align: center;
    color: #64748b;
    margin-top: 10px;
    font-size: 10px;
}

/* MOBILE */
@media (max-width: 700px) {
    body {
        padding: 5px;
    }

    .banner {
        height: 100px;
    }

    .table-wrap {
        padding: 3px;
    }

    th, td {
        padding: 5px 2px;
        font-size: 8px;
    }
}

/* SINGLE-PAGE PRINT */
@media print {
    @page {
        size: landscape;
        margin: 6mm;
    }

    body {
        padding: 0;
        background: white;
    }

    .banner {
        height: 100px;
    }

    .table-wrap {
        box-shadow: none;
    }

    table {
        page-break-inside: avoid;
    }
}
</style>
</head>

<body>
<main class="page">

    <!-- COLLEGE IMAGE -->
    <header class="banner">
        <img src="image.png"
             alt="Saveetha Engineering College">
    </header>

    <h1>WEEKLY CLASS TIMETABLE</h1>

    <p class="subtitle">
        Academic Year 2026–2027 | Odd Semester |
        8:00 AM – 4:30 PM
    </p>

    <section class="table-wrap">
        <table>
            <thead>
                <tr>
                    <th>DAY</th>
                    <th>8:00–9:30 AM</th>
                    <th>9:44–11:14 AM</th>
                    <th>11:14 AM–12:44 PM</th>
                    <th>12:44–1:15 PM</th>
                    <th class="break-head">LUNCH</th>
                    <th>2:44–3:00 PM</th>
                    <th>3:00–4:30 PM</th>
                </tr>
            </thead>

            <tbody>
                <tr>
                    <th>MONDAY</th>
                    <td class="free"><strong>FREE SLOT</strong>—</td>
                    <td class="free"><strong>FREE SLOT</strong>—</td>
                    <td class="subject">
                        Fundamentals of Web Application Development
                    </td>
                    <td class="free"><strong>FREE SLOT</strong>—</td>
                    <td class="break" rowspan="6">
                        LUNCH BREAK · 1:15–2:44 PM
                    </td>
                    <td class="free"><strong>FREE SLOT</strong>—</td>
                    <td class="subject">
                        Deep Learning and Its Applications
                    </td>
                </tr>

                <tr>
                    <th>TUESDAY</th>
                    <td class="subject">Python Programming</td>
                    <td class="subject">
                        Fundamentals of Web Application Development
                    </td>
                    <td class="subject">
                        Fundamentals of Web Application Development
                    </td>
                    <td class="free"><strong>FREE SLOT</strong>—</td>
                    <td class="free"><strong>FREE SLOT</strong>—</td>
                    <td class="subject">
                        Introduction to Machine Learning
                    </td>
                </tr>

                <tr>
                    <th>WEDNESDAY</th>
                    <td class="subject">Python Programming</td>
                    <td class="subject">
                        Deep Learning and Its Applications
                    </td>
                    <td class="subject">
                        Deep Learning and Its Applications
                    </td>
                    <td class="free"><strong>FREE SLOT</strong>—</td>
                    <td class="free"><strong>FREE SLOT</strong>—</td>
                    <td class="subject">
                        Introduction to Machine Learning
                    </td>
                </tr>

                <tr>
                    <th>THURSDAY</th>
                    <td class="subject">Python Programming</td>
                    <td class="subject">
                        Deep Learning and Its Applications
                    </td>
                    <td class="subject">
                        Deep Learning and Its Applications
                    </td>
                    <td class="free"><strong>FREE SLOT</strong>—</td>
                    <td class="free"><strong>FREE SLOT</strong>—</td>
                    <td class="subject">
                        Introduction to Machine Learning
                    </td>
                </tr>

                <tr>
                    <th>FRIDAY</th>
                    <td class="subject">Python Programming</td>
                    <td class="subject">
                        Deep Learning and Its Applications
                    </td>
                    <td class="subject">
                        Deep Learning and Its Applications
                    </td>
                    <td class="free"><strong>FREE SLOT</strong>—</td>
                    <td class="free"><strong>FREE SLOT</strong>—</td>
                    <td class="subject">
                        Introduction to Machine Learning
                    </td>
                </tr>

                <tr>
                    <th>SATURDAY</th>
                    <td class="subject">
                        Fundamentals of Web Application Development
                    </td>
                    <td class="free"><strong>FREE SLOT</strong>—</td>
                    <td class="free"><strong>FREE SLOT</strong>—</td>
                    <td class="free"><strong>FREE SLOT</strong>—</td>
                    <td class="free"><strong>FREE SLOT</strong>—</td>
                    <td class="free"><strong>FREE SLOT</strong>—</td>
                </tr>

                <tr>
                    <th>SUNDAY</th>
                    <td class="free"><strong>NO SESSION</strong>Holiday</td>
                    <td class="free"><strong>NO SESSION</strong>Holiday</td>
                    <td class="free"><strong>NO SESSION</strong>Holiday</td>
                    <td class="free"><strong>NO SESSION</strong>Holiday</td>
                    <td class="break">HOLIDAY</td>
                    <td class="free"><strong>NO SESSION</strong>Holiday</td>
                    <td class="free"><strong>NO SESSION</strong>Holiday</td>
                </tr>
            </tbody>
        </table>

        <div class="legend">
            <span class="legend-class">Scheduled Class</span>
            <span class="legend-free">Free Slot / No Session</span>
            <span class="legend-break">Lunch Break</span>
        </div>
    </section>

    <footer>
        Saveetha Engineering College | Academic Year 2026–2027
    </footer>

</main>
</body>
</html>

```
# OUTPUT
<img width="1910" height="1005" alt="image" src="https://github.com/user-attachments/assets/9c298c7f-e7d7-4190-bee5-2495c7fc5ddc" />

# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
