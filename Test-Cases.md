<html>
   <body>
      <h2>Swipe to view the full table 👇</h2>
      <hr>
      <table style="border-collapse: collapse; width: 200%; font-family: Arial, sans-serif; margin: 20px 0;">
         <thead style="background-color: #f4f4f4;">
            <tr>
               <th style="border: 1px solid #ddd; padding: 10px; text-align: center;">Test&nbsp;ID</th>
               <th style="border: 1px solid #ddd; padding: 10px; text-align: center;">Test&nbsp;Description</th>
               <th style="border: 1px solid #ddd; padding: 10px; text-align: center;">Pre&nbsp;Condition</th>
               <th style="border: 1px solid #ddd; padding: 10px; text-align: center;">Test&nbsp;Steps</th>
               <th style="border: 1px solid #ddd; padding: 10px; text-align: center;">Test&nbsp;Data&nbsp;(Inputs)</th>
               <th style="border: 1px solid #ddd; padding: 10px; text-align: center;">Expected&nbsp;Results</th>
               <th style="border: 1px solid #ddd; padding: 10px; text-align: center;">Actual&nbsp;Results</th>
               <th style="border: 1px solid #ddd; padding: 10px; text-align: center;">Pass&nbsp;/&nbsp;Fail</th>
            </tr>
         </thead>
         <tbody>
            <tr>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">TC&#8209;01</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Validate that the system correctly creates a new volunteer profile when valid inputs are submitted via the Volunteer Management interface</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Manager is logged in</td>
               <td style="border: 1px solid #ddd; padding: 10px;">1. Open the Volunteer Management interface<br><br>2. Click the "Add Volunteer" button<br><br>3. Enter all required fields with valid information<br><br>4. Submit the form</td>
               <td style="border: 1px solid #ddd; padding: 10px;">
                  <pre style="margin: 0;">volunteers:
  id: "vol123"
  userId: "user123"
  fullName: "John Doe"
  birthDate: "1999-01-01"
  phoneNumber: "0501234567"
  skills: ["Thinking"]
  hobbies: ["Drawing"]
  languages: ["Hebrew"]
  createdAt: 1748195823
  isActive: true</pre>
               </td>
               <td style="border: 1px solid #ddd; padding: 10px;">The system saves the new volunteer to the database, displays a confirmation message, and includes the new profile in the volunteer list</td>
               <td style="border: 1px solid #ddd; padding: 10px;">As Expected</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Pass</td>
            </tr>
            <tr>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">TC&#8209;02</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Validate that the system correctly generates a volunteer report based on manager-specified report type and filters</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Manager is logged in and relevant data exists in the appointments and attendance collections</td>
               <td style="border: 1px solid #ddd; padding: 10px;">1. Open the Report Generation interface<br><br>2. Select the report type: "volunteer_attendance_summary"<br><br>3. Provide filter values: start date, end date, and volunteer IDs<br><br>4. Click "Generate Report"</td>
               <td style="border: 1px solid #ddd; padding: 10px;">
                  <pre style="margin: 0;">reports:
  type: "volunteer_attendance_summary"
  filters:
    startDate: "2025-05-01"
    endDate: "2025-05-15"
    volunteerIds: ["vol123", "vol456"]</pre>
               </td>
               <td style="border: 1px solid #ddd; padding: 10px;">A document is created in the reports collection with the specified type and filters. The system generates and displays a summary of attendance status and hours served per volunteer within the given date range</td>
               <td style="border: 1px solid #ddd; padding: 10px;">As Expected</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Pass</td>
            </tr>
            <tr>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">TC&#8209;03</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Validate that the system correctly updates an existing resident's profile when a manager modifies data</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Manager is logged in and the resident exists in the residents collection</td>
               <td style="border: 1px solid #ddd; padding: 10px;">1. Open the Resident Management interface<br><br>2. Locate and select the resident to update<br><br>3. Click the "Edit" button<br><br>4. Modify one or more resident fields<br><br>5. Submit the form</td>
               <td style="border: 1px solid #ddd; padding: 10px;">
                  <pre style="margin: 0;">residents:
  id: "res123"
  phoneNumber: "0523456789"
  education: "High School"
  languages: ["Hebrew"]
  notes: "Updated contact and preferences"</pre>
               </td>
               <td style="border: 1px solid #ddd; padding: 10px;">The system validates and updates the specified fields in the resident's document in the residents collection. A success message is shown, and the updated information appears in the Resident Management interface</td>
               <td style="border: 1px solid #ddd; padding: 10px;">As Expected</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Pass</td>
            </tr>
            <tr>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">TC&#8209;04</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Validate that the system allows a manager to view and update a volunteer's attendance record for a specific appointment through the Attendance Management interface</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Manager is logged in and an attendance record exists for the selected volunteer and appointment</td>
               <td style="border: 1px solid #ddd; padding: 10px;">1. Open the Attendance Management interface<br><br>2. Filter by volunteer ID or date range<br><br>3. Locate the attendance entry to be updated<br><br>4. Change the attendance status (e.g., from "absent" to "present")<br><br>Submit the form</td>
               <td style="border: 1px solid #ddd; padding: 10px;">
                  <pre style="margin: 0;">attendance:
  id: "att789"
  volunteerId: "vol123"
  appointmentId: "app456"
  status: "present"
  notes: "Corrected after confirmation"
  updatedAt: "2025-05-25T10:30:00Z"</pre>
               </td>
               <td style="border: 1px solid #ddd; padding: 10px;">The system updates the specified fields in the attendance document, including the new status, notes, and updatedAt timestamp. The updated record appears in the Attendance Management interface and is reflected in relevant reports</td>
               <td style="border: 1px solid #ddd; padding: 10px;">As Expected</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Pass</td>
            </tr>
            <tr>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">TC&#8209;05</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Validate that the system allows a manager to cancel an existing calendar slot by updating its status and availability in the Calendar Management interface</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Manager is logged in and a calendar slot with the specified ID exists in the calendar_slots collection</td>
               <td style="border: 1px solid #ddd; padding: 10px;">1. Open the Calendar Management interface<br><br>2. Locate and select an existing calendar slot<br><br>3. Click the "Edit" button<br><br>4. Change the slot’s status to "canceled" and add a cancellation note<br><br>5. Submit the form</td>
               <td style="border: 1px solid #ddd; padding: 10px;">
                  <pre style="margin: 0;">calendar_slots:
  id: "slot234"
  status: "canceled"
  isOpen: false
  date: "2025-06-10"
  startTime: "14:00"
  endTime: "16:00"
  notes: "Canceled due to maintenance"
  updatedAt: "2025-05-25T11:45:00Z"</pre>
               </td>
               <td style="border: 1px solid #ddd; padding: 10px;">The system updates the calendar slot's status to canceled and marks it as closed. The changes appear in the Calendar Management interface, and the slot is no longer visible to volunteers in the scheduling interface</td>
               <td style="border: 1px solid #ddd; padding: 10px;">As Expected</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Pass</td>
            </tr>
            <tr>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">TC&#8209;06</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Validate that the system allows a manager to delete a volunteer's record when they have no past or upcoming appointments</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Manager is logged in and the volunteer is not assigned to any appointments in the appointments collection</td>
               <td style="border: 1px solid #ddd; padding: 10px;">1. Open the Volunteer Management interface<br><br>2. Locate and select a volunteer with no past or upcoming appointments<br><br>3. Click the "Delete" button<br><br> 4.Confirm the action in the prompt<br><br>Submit the update</td>
               <td style="border: 1px solid #ddd; padding: 10px;">
                  <pre style="margin: 0;">N/A</pre>
               </td>
               <td style="border: 1px solid #ddd; padding: 10px;">The system deletes the volunteer's record, removing it from the volunteer list and the database</td>
               <td style="border: 1px solid #ddd; padding: 10px;">As Expected</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Pass</td>
            </tr>
            <tr>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">TC&#8209;07</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Validate that the system correctly updates an existing volunteer's profile when a manager modifies volunteer information through the Volunteer Management interface</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Manager is logged in and the volunteer exists in the volunteers collection</td>
               <td style="border: 1px solid #ddd; padding: 10px;">1. Open the Volunteer Management interface<br><br>2. Locate and select an existing volunteer<br><br>3. Click the "Edit" button<br><br>4. Modify one or more fields (e.g., phone number, skills)<br><br>5. Submit the form</td>
               <td style="border: 1px solid #ddd; padding: 10px;">
                  <pre style="margin: 0;">volunteers:
  id: "vol234"
  phoneNumber: "+972503334444"
  skills: ["Cooking", "Reading"]
  languages: ["Hebrew", "Russian"]
  notes: "Updated contact and preferences"
  updatedAt: "2025-05-25T13:30:00Z"</pre>
               </td>
               <td style="border: 1px solid #ddd; padding: 10px;">The system applies the changes to the volunteer's document. The updated fields are saved in the volunteers collection, and the new values are immediately reflected in the Volunteer Management interface</td>
               <td style="border: 1px solid #ddd; padding: 10px;">As Expected</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Pass</td>
            </tr>
            <tr>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">TC&#8209;08</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Validate that the system prevents a manager from deleting a volunteer if their ID appears in the volunteerIds array of any appointment, regardless of date</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Manager is logged in and the volunteer is assigned to one or more appointments in the appointments collection</td>
               <td style="border: 1px solid #ddd; padding: 10px;">1. Open the Volunteer Management interface<br><br>2. Locate and select a volunteer who is referenced in an appointment<br><br>3. Click the "Delete" button<br><br>4. Attempt to confirm the action</td>
               <td style="border: 1px solid #ddd; padding: 10px;">
                  <pre style="margin: 0;">N/A</pre>
               </td>
               <td style="border: 1px solid #ddd; padding: 10px;">The system blocks the deletion attempt and displays a message stating that the volunteer cannot be deleted because they are assigned to one or more appointments. The volunteer remains active in the system</td>
               <td style="border: 1px solid #ddd; padding: 10px;">As Expected</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Pass</td>
            </tr>
            <tr>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">TC&#8209;09</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Validate that a volunteer can confirm their attendance for a scheduled appointment using the Volunteer Dashboard interface, and that the attendance record is updated accordingly</td>
               <td style="border: 1px solid #ddd; padding: 10px;">The volunteer is logged in and assigned to a scheduled appointment for the current date</td>
               <td style="border: 1px solid #ddd; padding: 10px;">1. Open the Volunteer Dashboard interface<br><br>2. View today's scheduled appointments<br><br>3. Click "Confirm Attendance" next to the appointment<br><br>4. Submit the confirmation</td>
               <td style="border: 1px solid #ddd; padding: 10px;">
                  <pre style="margin: 0;">attendance:
  id: "att001"
  volunteerId: "vol789"
  appointmentId: "app345"
  status: "present"
  confirmedAt: "2025-05-25T10:02:00Z"</pre>
               </td>
               <td style="border: 1px solid #ddd; padding: 10px;">The system creates a new attendance record with status: 'present' and logs the confirmation time. The volunteer sees a confirmation message, and the new record is displayed in the Attendance Management interface</td>
               <td style="border: 1px solid #ddd; padding: 10px;">As Expected</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Pass</td>
            </tr>
            <tr>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">TC&#8209;10</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Validate that the system prevents a volunteer from booking an appointment if required profile fields are missing</td>
               <td style="border: 1px solid #ddd; padding: 10px;">The volunteer is logged in and their profile is incomplete (missing required fields such as skills or languages)</td>
               <td style="border: 1px solid #ddd; padding: 10px;">1. Open the Calendar Scheduling interface<br><br>2. Select a slot from the available slots<br><br>3. Click "Book Session"</td>
               <td style="border: 1px solid #ddd; padding: 10px;">
                  <pre style="margin: 0;">volunteers:
  id: "vol123"
  userId: "user123"
  fullName: "John Doe"
  birthDate: "1999-01-01"
  phoneNumber: "0501234567"
  skills: []
  hobbies: []
  languages: []
  createdAt: 1748195823
  isActive: true</pre>
               </td>
               <td style="border: 1px solid #ddd; padding: 10px;">The system blocks the booking and displays a message indicating that the volunteer profile must be completed before scheduling appointments. The booking does not proceed</td>
               <td style="border: 1px solid #ddd; padding: 10px;">As Expected</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Pass</td>
            </tr>
            <tr>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">TC&#8209;11</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Validate that the system allows a manager to manually update a volunteer's attendance status (e.g., from "absent" to "present") using the Attendance Management interface</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Manager is logged in and an attendance record already exists for the volunteer and appointment</td>
               <td style="border: 1px solid #ddd; padding: 10px;">1. Open the Attendance Management interface<br><br>2. Locate the volunteer's attendance record<br><br>3. Click "Edit"<br><br>Change the attendance status<br><br>Submit the form</td>
               <td style="border: 1px solid #ddd; padding: 10px;">
                  <pre style="margin: 0;">attendance:
  id: "att567"
  volunteerId: "vol321"
  appointmentId: "app654"
  status: "present"
  notes: "Manually corrected"
  updatedAt: "2025-05-25T14:15:00Z"</pre>
               </td>
               <td style="border: 1px solid #ddd; padding: 10px;">The system updates the specified fields in the attendance document. The new status and notes are reflected in the Attendance Management interface and included in future reports</td>
               <td style="border: 1px solid #ddd; padding: 10px;">As Expected</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Pass</td>
            </tr>
            <tr>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">TC&#8209;12</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Validate that the system allows a manager to reactivate a previously deactivated volunteer by setting isActive to true</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Manager is logged in and the volunteer's isActive field is currently false</td>
               <td style="border: 1px solid #ddd; padding: 10px;">1. Open the Volunteer Management interface<br><br>2. Filter or search for inactive volunteers<br><br>3. Select the deactivated volunteer<br><br>4. Click "Reactivate"<br><br>Submit the action</td>
               <td style="border: 1px solid #ddd; padding: 10px;">
                  <pre style="margin: 0;">volunteers:
  id: "vol999"
  userId: "user999"
  fullName: "Alex Smith"
  birthDate: "1999-02-02"
  phoneNumber: "0529876543"
  skills: ["Leadership"]
  hobbies: ["Painting"]
  languages: ["English"]
  createdAt: 1748204583
  isActive: true</pre>
               </td>
               <td style="border: 1px solid #ddd; padding: 10px;">The system updates the volunteer's isActive field to true. The volunteer is restored to the active list and becomes eligible for scheduling, matching, and reporting</td>
               <td style="border: 1px solid #ddd; padding: 10px;">As Expected</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Pass</td>
            </tr>
            <tr>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">TC&#8209;13</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Validate that the system allows a manager to add brief feedback note to an appointment</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Manager is logged in and the appointment exists</td>
               <td style="border: 1px solid #ddd; padding: 10px;">1. Open the Appointment Management interface<br><br>2. Select a completed appointment<br><br>3. Add a feedback note<br><br>4. Submit the form</td>
               <td style="border: 1px solid #ddd; padding: 10px;">
                  <pre style="margin: 0;">appointments:
  id: "app888"
  calendarSlotId: "slot888"
  residentIds: ["res123"]
  volunteerIds: ["vol123"]
  status: "upcoming"
  createdAt: "2025-05-15T12:15:00Z"
  updatedAt: "2025-05-25T15:30:00Z"
  notes: "Resident enjoyed the session"</pre>
               </td>
               <td style="border: 1px solid #ddd; padding: 10px;">The system saves the feedback in the notes field. It appears in the appointment details</td>
               <td style="border: 1px solid #ddd; padding: 10px;">As Expected</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Pass</td>
            </tr>
         </tbody>
      </table>
   </body>
</html>