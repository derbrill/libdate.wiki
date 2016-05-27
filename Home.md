Welcome to the libdate wiki!

## Usage

To use this library, don't use *string* for date, but just *commas*. 

For example this is **wrong**:

    put "2010,1,1" into temp
    put  libDate_DayNumber(temp)

On the contrary this is **correct**:

    put 2010,1,1 into temp
    put  libDate_DayNumber(temp)

## List of functions and messages

* [[libDate_AbbrevFormat()]]
* [[libDate_CalendarWeekISO()]]
* [[libdate_DateInDaysFrom()]]
* [[libdate_DayOfWeek()]]
* [[libdate_DayOfYear()]]
* [[libdate_DaysBetween()]]
* [[libdate_DaysInMonth()]]
* [[libdate_DaysOfCalendarWeekISO()]]
* [[libdate_IsLeapYear()]]
* [[libdate_ListLangs()]]
* [[libdate_today()]]