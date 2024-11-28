# Workshop with Data
* Netflix data
* Hospital data

## Steps of workshop

### 1. Describe data
```
Data from my tabular, pls create data dict 
```

Data dictionary

Column Name | Data Type | Description
-- | -- | --
date | DATETIME | The date and time of the patient's record entry.
patient_id | STRING | Unique identifier for each patient, in a specific format.
patient_gender | CHAR | Gender of the patient, represented as a single character (M for Male, F for Female).
patient_age | INTEGER | Age of the patient in years.
patient_sat_score | INTEGER | Satisfaction score of the patient, on a scale (possibly 1-10); NULL if not available.
patient_first_inital | CHAR | First initial of the patient's first name.
patient_last_name | STRING | Last name of the patient.
patient_race | STRING | Patient’s race or ethnicity.
patient_admin_flag | BOOLEAN | Indicates if the patient is an administrative case (TRUE for yes, FALSE for no).
patient_waittime | INTEGER | Wait time in minutes for the patient before consultation.
department_referral | STRING | Name of the department the patient was referred to; None if no referral.

### 2. Import data into Power BI or Excel
* Working with Power Query
  * View => Column quality, distribution and profile
* Explore your data !!
  * Date time format (Change data type)
  * Fistname and lastname (Transform => Merge column)

### 3. Create Dashboard
* [Patients Emergency Room Visit Report](https://www.novypro.com/project/patients-emergency-room-visit-report-1)

### Count data
  * Create Measure

```
Total patient = COUNTROWS('Hospital_ER')
```


