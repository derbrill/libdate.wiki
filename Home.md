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

* [[libDate_AbbrevEnglishDate()]]
* [[libDate_AbbrevEnglishWeekdayName()]]
* [[libDate_AbbrevFormat()]]
* [[libDate_AbbrevSystemDate()]]
* [[libDate_AbbrevSystemWeekdayName()]]
* [[libdate_addMinutes()]]
* [[libDate_addMonths()]]
* [[libDate_CalendarWeekISO()]]
* [[libDate_dateFromFormat()]]
* [[libDate_dateFromNumber()]]
* [[libDate_dateFromSecond()]]
* [[libDate_DateInDaysFrom()]]
* [[libDate_DayNumber()]]
* [[libDate_DayOffset()]]
* [[libDate_dayOfWeek()]]
* [[libdate_DayOfYear()]]
* [[libdate_DaysBetween()]]
* [[libdate_DaysInMonth()]]
* [[libdate_DaysOfCalendarWeekISO()]]
* [[libDate_DaysBetween()]]
* [[libDate_DaysInMonth()]]
* [[libDate_DaysOfCalendarWeekISO()]]
* [[libDate_EnglishDate()]]
* [[libDate_EnglishWeekdayName()]]
* [[libDate_initNamesAndFormats]]
* [[libdate_IsLeapYear()]]
* [[libdate_ListLangs()]]
* [[libDate_LongEnglishDate()]]
* [[libDate_LongFormat()]]
* [[libDate_LongSystemDate()]]
* [[libDate_replaceFormatEnglish()]]
* [[libDate_replaceFormatSystem()]]
* [[libDate_reset]]
* [[libDate_SanityCheck()]]
* [[libDate_ShortEnglishDate()]]
* [[libDate_shortFormat()]]
* [[libDate_ShortSystemDate()]]
* [[libDate_SystemDat()]]
* [[libDate_SystemWeekdayName()]]
* [[libdate_TimeFromSeconds ()]]
* [[libdate_today()]]