# Dashboard Build Prompts

Below are three fully-structured build prompts for coding agents.

------------------------------------------------------------------------

# PROMPT 1 --- STUDENT DASHBOARD BUILD SPEC

**Goal:** Instantly show student how their courses translate into
outcomes.

------------------------------------------------------------------------

## Page Structure

**Layout Grid**

    Header
    Main Grid (3 columns)
    Footer

**Column Width Ratio**

    Left: 25%
    Center: 50%
    Right: 25%

------------------------------------------------------------------------

## Header Bar

Include: - Logo (left) - Student Name + Avatar (right) - Notification
icon - Settings icon

------------------------------------------------------------------------

## LEFT PANEL --- Academic Inputs

Cards stacked vertically:

### 1. Student Snapshot Card

Display: - Name - Grade level - Intended major - GPA - Graduation year

------------------------------------------------------------------------

### 2. Courses Taken Card

Scrollable list

Each row: - Course Name - Credit value - Status icon - ✔ transferable -
⚠ partial - ✖ not accepted

------------------------------------------------------------------------

### 3. Credit Summary Meter

Radial chart:

Label: **"Transfer Success Rate"**

Value example: `87%`

Color logic: - \>80 green - 60--80 yellow - \<60 red

------------------------------------------------------------------------

## CENTER PANEL --- Decision Engine

### Top Hero Card (Largest Element)

Display in bold:

    Projected Savings
    $12,450
    Graduate Early: 1 Semester

Include: - upward arrow icon - subtle gradient background

------------------------------------------------------------------------

### University Match Table

Columns: - University Name - Match % - Credits Accepted - Estimated Cost
After Credits - Graduation Time

Sort by Match %

Include mini progress bars in Match column.

------------------------------------------------------------------------

### Credit Transfer Map Visualization

Grid layout showing courses:

Example:

    Calculus → ✔ IU ✔ Purdue ✖ School C
    Physics → ✔ ✔ ✔
    History → ✖ ✖ ✔

Use color-coded checkmarks.

------------------------------------------------------------------------

## RIGHT PANEL --- Alerts + Recommendations

### Risk Alerts Card

Show warnings: - 2 courses may not transfer - 1 school rejects science
credit

------------------------------------------------------------------------

### AI Recommendations Card

Show 3 suggestions: - Take AP Statistics → adds +2 match points - Remove
Psychology → saves \$1,200 - Consider School B → better transfer rate

------------------------------------------------------------------------

### Timeline Bar

Horizontal progress bar:

    Planning Progress: 72%

------------------------------------------------------------------------

## Charts Required

1.  Donut chart → transfer rate\
2.  Horizontal bar chart → university matches\
3.  Timeline progress bar → planning completion

------------------------------------------------------------------------

## Interaction Rules

Hovering university row shows tooltip:

    Why this match score?
    • accepts math credits
    • rejects humanities
    • degree alignment high

------------------------------------------------------------------------

## Visual Priority Order

1.  Savings number
2.  Transfer %
3.  Top university
4.  Risk alerts

------------------------------------------------------------------------

------------------------------------------------------------------------

# PROMPT 2 --- COUNSELOR DASHBOARD BUILD SPEC

**Goal:** Show ability to manage hundreds of students instantly.

------------------------------------------------------------------------

## Layout

    Header
    Stats Row
    Main Grid

Grid:

    Left 70% → Student management
    Right 30% → Insights

------------------------------------------------------------------------

## Header

Include: - Counselor name - Total students count - Search bar - Filter
dropdown (Grade / Risk / College)

------------------------------------------------------------------------

## Stats Row (Top KPI Cards)

Display 4 cards horizontally:

1.  Total Students → 128
2.  On Track → 92
3.  Needs Attention → 24
4.  High Risk → 12

Color code: - green - yellow - red

------------------------------------------------------------------------

## LEFT PANEL --- Student Control Center

### Student Grid Table

Columns: - Name - GPA - Target School - Transfer Score - Status Dot -
Progress %

Status Dot Colors: - Green - Yellow - Red

------------------------------------------------------------------------

### Student Detail Slide Panel (click row)

Shows: - Course list - Credit risks - Match schools - Timeline - Notes
field

------------------------------------------------------------------------

### Bulk Actions Bar

Buttons: - Export reports - Email students - Flag risk - Assign
recommendation

------------------------------------------------------------------------

## RIGHT PANEL --- Counselor Intelligence

### Risk Heatmap Chart

Matrix: Rows → subjects\
Columns → number of students struggling

------------------------------------------------------------------------

### Insights Card

    Most students losing credits in Biology.
    Consider advising alternative course.

------------------------------------------------------------------------

### Upcoming Deadlines Timeline

Vertical timeline: - Application deadlines - Course deadlines - Exam
dates

------------------------------------------------------------------------

### Workload Saved Meter

Gauge chart:

    Time Saved: 62%

------------------------------------------------------------------------

## Charts Required

-   Heatmap grid
-   Gauge chart
-   Status distribution donut

------------------------------------------------------------------------

## Visual Priority Order

1.  Students needing attention
2.  Student grid
3.  Risk insights
4.  Deadlines

------------------------------------------------------------------------

------------------------------------------------------------------------

# PROMPT 3 --- PARENT DASHBOARD BUILD SPEC

**Goal:** Immediately reassure parent financially.

------------------------------------------------------------------------

## Layout

    Header
    Hero Savings Section
    Comparison Section
    Risk Section

------------------------------------------------------------------------

## Header

Include: - Student name - Parent mode toggle - Print report button

------------------------------------------------------------------------

## HERO SECTION (Full Width)

Large centered numbers:

    Projected College Savings
    $18,200
    Confidence Score: 91%

Include: - big typography - animated count-up effect

------------------------------------------------------------------------

## COLLEGE COMPARISON CARDS

Display 3--5 horizontal cards.

Each card shows: - College Name - Net Cost After Credits - Years to
Graduate - Credits Accepted - ROI Score

Highlight best option with badge:

    BEST VALUE

------------------------------------------------------------------------

## FINANCIAL BREAKDOWN CHART

Stacked bar chart:

Cost components: - Tuition - Housing - Books - Fees

Overlay savings segment in green.

------------------------------------------------------------------------

## RISK SECTION

Warning cards: - Choosing School C adds \$9,000 - Course X doesn't
transfer anywhere

------------------------------------------------------------------------

## PROGRESS TRACKER

Horizontal bar:

    Degree Already Completed: 28%

------------------------------------------------------------------------

## SIMPLE DECISION SUMMARY PANEL

    Best choice financially: Purdue
    Fastest graduation: IU
    Highest credit acceptance: Ball State

------------------------------------------------------------------------

## Charts Required

-   Stacked bar cost comparison
-   ROI ranking bar chart
-   Confidence meter

------------------------------------------------------------------------

## Visual Priority Order

1.  Savings number
2.  Best value school
3.  Cost comparison
4.  Risk warnings

------------------------------------------------------------------------

------------------------------------------------------------------------

# GLOBAL UI RULES FOR ALL DASHBOARDS

### Style

-   rounded cards
-   soft shadows
-   white background
-   subtle gradients for key stats

### Colors

Semantic only: - green → good - yellow → caution - red → risk - blue →
neutral info

------------------------------------------------------------------------

### Fonts

-   Headings → bold sans-serif
-   Metrics → extra bold
-   Labels → light

------------------------------------------------------------------------

### Animation

Allowed: - counter animation - hover highlight - smooth transitions

Not allowed: - long loading animations - scrolling dashboards - hidden
data tabs

------------------------------------------------------------------------

# Dummy Data Requirements

Populate with believable demo data:

Students: - 100--150 entries

Universities: - 10--15

Courses: - 8--12 per student

Financial values: - realistic tuition ranges

------------------------------------------------------------------------
