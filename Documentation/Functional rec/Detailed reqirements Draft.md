**PATIENT USECASE**



**View tasks**

•task checklist of patients duties for the day.

	- timeframe (expected completion of the duty)

	- details of duty (how it should be performed)



**Complete task**

•check off exercise from workout routine in daily task checklist

	-capture number of reps/ duration of walk (depending on exercise)

	-indicate ease of execution

•check off medication intake form medicating schedule in daily task checklist

	-indicate time of medical intake

	-list of medication taken and additional relevant dentals to take into account (i.e. resisted to take injection)

•check off nutrition intake from diet plan in daily task checklist

	-indicate nutritional ingredients and portions consumed etc

	-indicate rejected or replaced ingredient in case of allergies/preference or availability



(each duty completed gets points awarded according to how satisfactory it was fulfilled depending on the metric use to measure it for performance stats. i.e. timeliness of medication intake, portions of nutritional consumption and duration exercise. notifications are sent to the device to remind patient)



**view Performance stats**

• graphic visualisation of how consistent and satisfactory the patient completes their duties over time

	-(i.e. takes medication, dose exercise, eats nutrition)





**view heath record**

• health condition stats

	- graphic / visualisation of patient's overall health condition over time, (AI generated) composed from previous tests and check-ups results

• view health status

	- current illnesses and heath issues (i.e. type 2 diabetes, stroke etc)

	- latest health test result (i.e. blood pressure,Body Temperature,Heart Rate, sugar levels, iron levels ,Respiration Rate etc)





**view appointment schedule**

• view routine check-up schedule and next appointment
	- upcoming appointments 
	- appointment history 
	- missed / cancelled appointments 


**view Documentation**

• view doctors prescription (downloadable)

• view doctors note (downloadable)

• view test results (downloadable)



**CARETAKER USECASE**

// this role is optional

// the responsibilities revert to the patient or the doctor



**schedule visitation**

• setup routine check-up schedule (for regular maintenance)

• schedule appointment (to ensure no health risks if performance stats or vital health signals drop)



**Upload document**

•doctors prescription

	-(scan doc or pdf from email)

•doctors note

	-(scan doc or pdf from email)

•heath test results

	-(scan doc or pdf from email)


**test**


**DOCTOR USECASE**



**create treatment plan**

•set treatment requirements based on patient health issues

	-indicate medication required and usage (i.e.  insulin for Diabetes)

	-recommend workout exercises  (i.e. swimming or walking for arthritis)

	-indicate nutrition requirements  (i.e.  omega-3 fatty acids for Alzheimer's)



**capture health record** // AI agent generated ?(read uploaded heath test results document)

•capture/update health status

	-blood pressure, sugar levels, iron levels etc

	-capture/update list of patients illnesses and health issues(symptoms, severity, possible cause, diagnosis etc)

•generate health condition stats // AI agent generated ?

	-graphic visualisation of patient's overall health condition over time, from previous tests and check-ups results





**Create routine schedule**(using treatment plan)// AI agent generated ?

•create meal plan (to meet nutritional requirements)

	- ingredients, portions

•create workout routine (to treat underlying health issues)

	-duration/reps

•create medicating plan

	-times and medication

•set daily duties task checklist

	- award points for tasks performed

	- send reminder notifications for tasks to be completed timely



**Auto adjust schedule plan** // AI agent generated ?

•respond to excercise progression

	-adjust exercise intencity in moderation to patients performance (reduce/ increase reps and duration).

	-adjust workout routine to incorporate manageable exercises (replace dificult to execute exercises)

•adapt to meal review

	-adjust diet plan to accommodate allergies and preferences (change recipies/replace ingredients )





**Review performance**
•provide feedback on patient's performance

	- tips on where and how to improve

	- advise on what potential shortcomings

	- suggest preventive measures on potential threats



**Submit patient requirements**

•treatment requirements

	- medication for unresolving illnesses (i.e. autoimmune diseases)

	- treatment for health issue (i.e. physio for stroke patient )

•financial aid for urgent appointment

	- operation (i.e. Laser surgery for caner threat)

	- heath test (i.e. MIR scan for possible tumour threat)





**STAKEHOLDER USECASE**

(medical aid/pharmacy/Hospital)



**Offer sollution (for patient reqirements)**

•recommend medical aid plan

	-sugest an suitable medical plan for non affording patient



•recommend Treatment

	-suggest new medication to treat unresolved heath issues

	-suggest physiotherapy

