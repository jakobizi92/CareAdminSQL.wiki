SQL CAREADMIN + Commands


****SQL query to retrieve information on individuals who received the reports today.****


`select *from DailyAuditReport`
`join resident on DailyAuditReport.ResidentId=resident.id`
`join facility on Resident.FacilityId=Facility.id`
`where FacilityName = 'long beach'`
`and DateDischargedOrExpired is null `
`and CAST(ReportUploadTime AS DATE) = '2024-01-24'`