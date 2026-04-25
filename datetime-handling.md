# POS.HQ.AspNetCore

## DateTime handling

In current system we have 2 kinds of DateTime.
Current malaysian datetime 10 MAY 2023 14:15:30.0000

1. DateTime with timestamp(UTC), EG: 10 MAY 2023 06:15:30.0000, 
2. DateTime without timestamp - Date only, EG: 10 MAY 2023 00:00:00.0000


### Saving UTC DateTime
### How to handle under normal circumstances
1. IssuedDateUtc = DateTime.UtcNow, update when document is issued.
2. CancelledDateUtc = DateTime.UtcNow, update when document is cancelled.
3. LastEditiedDateUtc = DateTime.UtcNow, update when document is edited. (Draft to Draft/Issue/Close.../Cancelled/Close/Rejected/Deleted etc...)
4. RejectedDateUtc = DateTime.UtcNow, update when document is rejected. (Purchase Order future enhancement)


### Saving UTC DateTime
#### For special case like Purchase Order module IssuedDateUtc and CancelledDateUtc is user selectable, it can be backdated or future dates, so we cannot use DateTime.UtcNow
1. UI will need to pass the date user selected as string without timestamp to API, EG "2023-05-10".
2. API will need to use ConvertStringDateTimeToUtcBasedOnTenantTimeZone("string") or ConvertStringDateTimeToUtcBasedOnTenantTimeZoneAsync("string") and parse the string date "2023-05-10" to DateTime with timestamp(UTC) based on user timezone, EG: user is using Malaysian timezone which is 8 hours more than UTC, "2023-05-10" will be parsed to "2023-05-09 16:00:0000".
3. Save using converted DateTime.


### Saving UTC DateTime
##### DateTime not in DocumentEntity and RejectableDocumentEntity, EG: ExpectedDeliveryDate in Purchase Order or InvoiceDate in GRN...(DateTime without timestamp)
1. UI will need to pass the date user selected as string without timestamp to API, EG "2023-05-10".
2. API will need to use DateTime.Parse("string") and parse the string date "2023-05-10" to DateTime without timestamp, regardless of which timezone user is using, EG: user is using Malaysian timezone which is 8 hours more than UTC or US Eastern timezone which is 4 hours less than UTC, "2023-05-10" will be parsed to "2023-05-10 00:00:0000".
3. Save using converted DateTime.


### Filtering
### Filtering UTC DateTime
1. UI will need to pass the date user selected as string without timestamp to API, EG "2023-05-10".
2. API will need to use ConvertStringDateTimeToUtcBasedOnTenantTimeZone("string") or ConvertStringDateTimeToUtcBasedOnTenantTimeZoneAsync("string") and parse the string date "2023-05-10" to DateTime with timestamp(UTC) based on user timezone, EG: user is using Malaysian timezone which is 8 hours more than UTC, "2023-05-10" will be parsed to "2023-05-9 16:00:0000".
3. Filter using converted DateTime.


### Filtering DateTime without timestamp
1. UI will need to pass the date user selected as string without timestamp to API, EG "2023-05-10".
2. API will need to use DateTime.Parse("string") and parse the string date "2023-05-10" to DateTime without timestamp, regardless of which timezone user is using, EG: user is using Malaysian timezone which is 8 hours more than UTC or US Eastern timezone which is 4 hours less than UTC, "2023-05-10" will be parsed to "2023-05-10 00:00:0000".
3. Filter using converted DateTime.


### Retrieving UTC DateTime for UI, we are converting it manually for now
##### TODO: When all utc changes are ready and clock providers is turned on at startup.cs, trace back ConvertUtcToDateTimeBasedOnTenantTimeZone_Temp only and remove the method, we dont need to convert it manually, if not we will be double converting since UI will auto convert when clock providers is turned on. 
1. After retrieving UTC DateTime from db, convert UTC DateTime to DateTime based on user timezone using ConvertUtcToDateTimeBasedOnTenantTimeZone_Temp(dateTime), EG: user is using Malaysian timezone which is 8 hours more than UTC "2023-05-09 16:00:0000" will be parsed to "2023-05-10 00:00:0000".
2. Return converted DateTime.


### Retrieving UTC DateTime for Report
1. After retrieving UTC DateTime from db, convert UTC DateTime to DateTime based on user timezone using ConvertUtcToDateTimeBasedOnTenantTimeZone(dateTime) or
ConvertUtcToDateTimeBasedOnTenantTimeZoneAsync(dateTime),
EG: user is using Malaysian timezone which is 8 hours more than UTC "2023-05-09 16:00:0000" will be converted to "2023-05-10 00:00:0000".
2. Return converted DateTime.


### Retrieving DateTime without timestamp
1. No conversion needed, return as saved.