# Lab: Foundations of Prompt Engineering for SQL Workflows

## Task 1: Identify - Clarify the Business Problem

### Business Question

Which of the patients have had repeated no-show appointments during the available period?

### Why This Matters

Repeated no-shows can reduce efficiency, waste time, and show which patients need extra reminders.

### Key Definition

A high-risk patient is a patient with 2 or more appointments where appointment_status = 'no_show'.

### Expected Output

Patient ID, patient name, insurance type, city, number of no-show appointments, and most recent no-show date.

## Task 2: Assemble - Break Down the Query Requirements

### Tables Needed

patients
appointments

### Joins

patients.patient_id = appointments.patient_id

### Columns Needed

patients.patient_id  
patients.patient_name  
patients.city  
patients.insurance_type  
appointments.appointment_id  
appointments.appointment_date  
appointments.appointment_status 

### Filters

appointment_status = 'no_show'

### Aggregation and Grouping

Group by patient_id, patient_name, insurance_type, and city
Count no-show appointments per patient using COUNT(appointments.appointment_id).  
Use MAX(appointments.appointment_date) to find the most recent no-show date.

### Output Requirements

Return one row per high-risk patient.  
A high-risk patient is a patient with 2 or more no-show appointments.  
Output patient_id, patient_name, insurance_type, city, no_show_count, and most_recent_no_show_date.  
Order by no_show_count descending, then patient_name ascending.

## Task 3: Execute - Initial Structured Prompt

```text
Task: Generate a SQLite query to identify patients with repeated no-show appointments in a healthcare operations database.

Schema:
patients(patient_id, patient_name, date_of_birth, city, insurance_type)
appointments(appointment_id, patient_id, provider_id, clinic_id, appointment_date, appointment_status, appointment_type)

Relationship:
patients.patient_id = appointments.patient_id

Constraints:
Use SQLite syntax.
A no-show appointment is defined as appointment_status = 'no_show'.
A high-risk patient is defined as a patient with 2 or more no-show appointments.
Only use the tables and columns listed in the schema.
Do not use date('now').

Output:
Return patient_id, patient_name, insurance_type, city, no_show_count, and most_recent_no_show_date.
Return one row per high-risk patient.
Order results by no_show_count descending, then patient_name ascending.

```

## Task 4: Execute - Initial AI-Generated SQL

```sql

SELECT
    p.patient_id,
    p.patient_name,
    p.insurance_type,
    p.city,
    COUNT(a.appointment_id) AS no_show_count,
    MAX(a.appointment_date) AS most_recent_no_show_date
FROM patients AS p
JOIN appointments AS a
    ON p.patient_id = a.patient_id
WHERE a.appointment_status = 'no_show'
GROUP BY
    p.patient_id,
    p.patient_name,
    p.insurance_type,
    p.city
HAVING COUNT(a.appointment_id) >= 2
ORDER BY
    no_show_count DESC,
    p.patient_name ASC;

```
This SQL was generated from the initial structured prompt. It identifies high-risk patients by counting no-show appointments and keeping only patients with 2 or more no-shows.

## Task 5: Verify - SQL Review Notes

The SQL looks correct. It uses the patients and appointments tables and joins them on patient_id.

It filters for appointment_status = 'no_show', groups by patient, and counts no-show appointments. The HAVING clause correctly keeps patients with 2 or more no-shows.

The output answers the question, but it could be better if it included clinic or provider info to give more context.

## Task 6: Verify - Revised Prompt and Improved SQL

### Revised Prompt

```text
Task:
Generate a SQLite query to find patients with repeated no-show appointments and include clinic/provider context.

Schema:
patients(patient_id, patient_name, city, insurance_type)
appointments(appointment_id, patient_id, provider_id, clinic_id, appointment_date, appointment_status)
providers(provider_id, provider_name, specialty)
clinics(clinic_id, clinic_name, city, region)

Relationships:
patients.patient_id = appointments.patient_id
providers.provider_id = appointments.provider_id
clinics.clinic_id = appointments.clinic_id

Constraints:
Use SQLite syntax.
A no-show is appointment_status = 'no_show'.
A high-risk patient has 2 or more no-shows.
Only use listed tables and columns.

Output:
Return patient_id, patient_name, insurance_type, patient_city, no_show_count, most_recent_no_show_date, clinics_involved, and specialties_involved.
Use GROUP_CONCAT(DISTINCT ...) for clinic names and specialties.
Order by no_show_count descending, then patient_name ascending.
```

### Improved SQL

```sql

SELECT
    p.patient_id,
    p.patient_name,
    p.insurance_type,
    p.city AS patient_city,
    COUNT(a.appointment_id) AS no_show_count,
    MAX(a.appointment_date) AS most_recent_no_show_date,
    GROUP_CONCAT(DISTINCT c.clinic_name) AS clinics_involved,
    GROUP_CONCAT(DISTINCT pr.specialty) AS specialties_involved
FROM patients AS p
JOIN appointments AS a
    ON p.patient_id = a.patient_id
JOIN clinics AS c
    ON a.clinic_id = c.clinic_id
JOIN providers AS pr
    ON a.provider_id = pr.provider_id
WHERE a.appointment_status = 'no_show'
GROUP BY
    p.patient_id,
    p.patient_name,
    p.insurance_type,
    p.city
HAVING COUNT(a.appointment_id) >= 2
ORDER BY
    no_show_count DESC,
    p.patient_name ASC;

```
I revised the prompt to include clinic and provider details. This makes the result more useful because it shows more context around the no-show patterns.

## Task 7: Verify - Testing or Inspection Evidence

I inspected the database schema and made sure the tables and columns used in the query exist.

The row counts matched the expected database setup:

patients: 50 rows  
appointments: 120 rows  
providers: 10 rows  
clinics: 3 rows  
reporting_context: 1 row

The valid appointment_status values were canceled, completed, and no_show.

The query should return one row per high-risk patient, where high-risk means 2 or more no-show appointments. The output includes the patient info, no-show count, most recent no-show date, clinics involved, and specialties involved.

This will match the business question because it identifies repeated no-show patients and adds more context for follow-ups.

The query returned 6 high-risk patients.

| patient_id | patient_name | insurance_type | patient_city | no_show_count | most_recent_no_show_date | clinics_involved | specialties_involved |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 28 | Brandon Carter | HMO | Lakewood | 2 | 2025-05-10 | Central City Medical Group | Psychiatry |
| 3 | Carlos Rivera | Medicare | Central City | 2 | 2025-02-14 | Central City Medical Group | Orthopedics |
| 8 | Hannah Davis | HMO | Happy Valley | 2 | 2025-03-06 | Happy Valley Community Clinic | Primary Care |
| 39 | Maya Stewart | Medicaid | Springville | 2 | 2025-04-28 | Happy Valley Community Clinic | Pediatrics |
| 17 | Quinn Lewis | Medicaid | Happy Valley | 2 | 2025-04-25 | Springville Family Health Center | Orthopedics,Pediatrics |
| 46 | Thomas Bell | Medicare | Springville | 2 | 2025-05-17 | Central City Medical Group | Neurology |

## Task 8: Verify - Reflection

I learned that AI gives better SQL when the prompt includes the business question, the exact schema, the joins, and the output I want.

The first prompt answered the main question, but the revised prompt was better because it added clinic and provider context. That made the SQL more useful for understanding no-show patterns.

Next time, I would still check the SQL myself because the AI can suggest a query, but the database schema decides if it is actually valid.
