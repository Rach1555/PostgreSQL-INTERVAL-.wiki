PostgreSQL provides several data types for working with dates and times. One of the most useful is the INTERVAL data type, which represents a duration or amount of time.

It is commonly used when calculating deadlines, measuring time differences, scheduling events, managing subscriptions, and performing date and time arithmetic.

For example, you can use an interval to add 7 days to a date, calculate a 3-hour duration, or determine a period between two timestamps.

In this article, we'll explore the [PostgreSQL INTERVAL](https://www.tpointtech.com/postgresql-interval) data type, its syntax, supported units, operators, and practical SQL examples.

What Is INTERVAL in PostgreSQL?

The INTERVAL data type in PostgreSQL represents a period of time.

It can store different time units, including:

Years

Months

Weeks

Days

Hours

Minutes

Seconds

Milliseconds

Microseconds

For example, an interval of 2 days 5 hours represents a duration consisting of two days and five hours.

PostgreSQL internally stores interval values using three separate components: months, days, and microseconds. This is important because calendar months have different lengths, and daylight-saving-time changes can affect the duration of a calendar day.

Syntax of PostgreSQL INTERVAL

You can specify an interval using the INTERVAL keyword followed by a time value.

Syntax

INTERVAL 'quantity unit';

Here:

INTERVAL specifies the data type.

quantity represents the numerical amount.

unit represents the time measurement, such as days, hours, or minutes.

Example

SELECT INTERVAL '5 days';

This query returns an interval representing five days.

Another example:

SELECT INTERVAL '2 hours 30 minutes';

It returns an interval of two hours and thirty minutes.

PostgreSQL INTERVAL Examples

Let's understand how to use different interval values.

1. Interval in Days

You can specify a duration using days.

SELECT INTERVAL '10 days';

This returns an interval representing ten days.

2. Interval in Hours

You can use hours to represent a time duration.

SELECT INTERVAL '5 hours';

This returns five hours.

3. Interval in Minutes

To represent a duration in minutes, execute:

SELECT INTERVAL '45 minutes';

This returns an interval of forty-five minutes.

4. Interval in Seconds

You can also specify seconds.

SELECT INTERVAL '30 seconds';

This returns an interval of thirty seconds.

5. Multiple Time Units

PostgreSQL allows you to combine multiple time units in one interval.

SELECT INTERVAL '2 days 5 hours 30 minutes';

This query returns a duration containing two days, five hours, and thirty minutes.

Adding INTERVAL to a Date

One common use of the INTERVAL data type is adding a duration to a date.

PostgreSQL supports the addition operator (+) for dates and intervals.

Example

SELECT DATE '2026-11-21' + INTERVAL '7 days';

This query adds seven days to the specified date.

The result is a timestamp because adding an interval to a date can include a time component.

You can also add months:

SELECT DATE '2026-11-21' + INTERVAL '2 months';

This returns a timestamp two calendar months after the specified date.

Adding INTERVAL to a Timestamp

You can add an interval to a timestamp to calculate a future date and time.

Example

SELECT TIMESTAMP '2026-11-21 10:00:00'
       + INTERVAL '3 hours';

This query adds three hours to the given timestamp.

The resulting timestamp is:

2026-11-21 13:00:00

Another example:

SELECT TIMESTAMP '2026-11-21 10:00:00'
       + INTERVAL '2 days 4 hours';

This adds two days and four hours to the timestamp.

Subtracting INTERVAL from a Date or Timestamp

PostgreSQL also supports subtracting an interval from a date or timestamp.

Example

SELECT DATE '2026-11-21' - INTERVAL '5 days';

This query subtracts five days from the specified date.

You can also subtract an interval from a timestamp:

SELECT TIMESTAMP '2026-11-21 15:00:00'
       - INTERVAL '2 hours';

The result is:

2026-11-21 13:00:00

This operation is useful when calculating previous dates or times.

Calculating the Difference Between Two Timestamps

PostgreSQL can calculate the difference between two timestamps using the subtraction operator.

The result is an interval.

Example

SELECT
    TIMESTAMP '2026-11-21 18:00:00'
    - TIMESTAMP '2026-11-21 10:00:00';

The result is:

08:00:00

This represents an eight-hour difference.

This operation is useful for calculating task durations, working hours, and elapsed time.

Using INTERVAL with Table Data

You can also use the INTERVAL data type when working with database tables.

Let's create a table named projects.

CREATE TABLE projects (
    project_id SERIAL PRIMARY KEY,
    project_name VARCHAR(100),
    start_date TIMESTAMP,
    duration INTERVAL
);

Here, the duration column stores the time period assigned to each project.

Now, insert some records:

INSERT INTO projects
(project_name, start_date, duration)
VALUES
('Website Development',
 TIMESTAMP '2026-11-21 09:00:00',
 INTERVAL '15 days'),

('Mobile Application',
 TIMESTAMP '2026-11-21 10:00:00',
 INTERVAL '30 days'),

('Database Design',
 TIMESTAMP '2026-11-21 11:00:00',
 INTERVAL '10 days');

To retrieve all project records, execute:

SELECT * FROM projects;

You can calculate the expected completion timestamp by adding the duration to the start date:

SELECT
    project_name,
    start_date,
    duration,
    start_date + duration AS expected_completion
FROM projects;

This query calculates an expected completion time for each project.

Using INTERVAL with Comparison Operators

You can compare interval values using comparison operators.

For example:

SELECT INTERVAL '5 days' > INTERVAL '3 days';

The result is:

true

You can also use comparisons in a WHERE clause.

SELECT *
FROM projects
WHERE duration > INTERVAL '12 days';

This query retrieves projects whose duration is greater than twelve days.

Using INTERVAL with Arithmetic Operators

PostgreSQL supports different arithmetic operations on interval values.

1. Addition

You can add two intervals together.

SELECT INTERVAL '2 days'
       + INTERVAL '5 hours';

This returns an interval of two days and five hours.

2. Subtraction

You can subtract one interval from another.

SELECT INTERVAL '5 days'
       - INTERVAL '2 days';

This returns an interval of three days.

3. Multiplication

You can multiply an interval by a numeric value.

SELECT INTERVAL '2 hours' * 3;

This returns six hours.

4. Division

You can divide an interval by a numeric value.

SELECT INTERVAL '4 hours' / 2;

This returns two hours.

Extracting Values from an INTERVAL

PostgreSQL provides the EXTRACT() function to retrieve individual fields from an interval.

Syntax

EXTRACT(field FROM interval_value);

Example: Extract Days

SELECT EXTRACT(
    DAY FROM INTERVAL '5 days 3 hours'
);

This returns 5.

Example: Extract Hours

SELECT EXTRACT(
    HOUR FROM INTERVAL '2 days 6 hours'
);

This returns 6.

Example: Extract Minutes

SELECT EXTRACT(
    MINUTE FROM INTERVAL '1 hour 30 minutes'
);

This returns 30.

The EXTRACT() function retrieves the specified field rather than converting the entire interval into a total number of units.

Using INTERVAL with AGE() Function

PostgreSQL provides the AGE() function to calculate the difference between two dates or timestamps.

It returns an interval expressed in years, months, and days.

Syntax

AGE(timestamp1, timestamp2);

Example

SELECT AGE(
    DATE '2026-11-21',
    DATE '2020-11-21'
);

This returns a calendar-based interval of six years.

You can also use AGE() with a single date argument to calculate the difference between that date and the current date.

SELECT AGE(DATE '2000-01-01');

Restricting INTERVAL Fields

PostgreSQL allows you to restrict the fields stored in an interval.

For example, you can define an interval that includes only days, or one that includes hours and minutes.

Example

CREATE TABLE task_schedule (
    task_id SERIAL PRIMARY KEY,
    task_duration INTERVAL DAY TO HOUR
);

This defines an interval column with day-to-hour field precision.

Another example:

CREATE TABLE meeting_schedule (
    meeting_id SERIAL PRIMARY KEY,
    meeting_duration INTERVAL HOUR TO MINUTE
);

This restricts the interval field range to hours and minutes.

Common Applications of PostgreSQL INTERVAL

The INTERVAL data type is useful in many database applications.

1. Project Management: Calculate project deadlines and estimated completion times.

2. Subscription Management: Represent subscription periods, such as one month or one year.

3. Appointment Scheduling: Calculate appointment durations and future meeting times.

4. Employee Attendance: Calculate working hours and time differences.

5. Order Management: Estimate delivery dates by adding a duration to an order timestamp.

6. Reporting Systems: Calculate time ranges for reports and historical data analysis.

Important Considerations When Using INTERVAL

Keep these points in mind when working with PostgreSQL intervals:

Use meaningful time units to make SQL statements readable.

Remember that a calendar month does not have a fixed number of days.

Be aware that INTERVAL '1 day' and INTERVAL '24 hours' can behave differently when working with time-zone-aware timestamps across daylight-saving-time changes.

Use EXTRACT() when you need an individual interval field.

Use AGE() when you need a calendar-based difference between dates.

Choose an appropriate interval field range when defining a restricted interval column.

Conclusion

The PostgreSQL INTERVAL data type is an important feature for managing durations and performing date and time calculations.

You can use it to add or subtract time from dates, calculate timestamp differences, compare durations, and manage scheduling information.

Understanding INTERVAL syntax, supported time units, arithmetic operators, and functions such as EXTRACT() and AGE() will help you write more effective PostgreSQL queries.

To explore more PostgreSQL data types, SQL commands, and database tutorials, visit TPointTech for additional learning resources.