<html>
   <body>
      <h1>Volunteer Management System</h1>
      <hr>
      <h2>Introduction</h2>
      <p>This document outlines the strategic objectives, requirements, and use‐case models of the Volunteer Management System for Neveh Horim, a retirement home in Jerusalem. Developed with a focus on scalability, efficiency, and user experience, the system aims to accelerate volunteer onboarding, streamline appointment scheduling, enable AI‐driven skill matching, and produce data‐driven reports to inform managerial decisions. Its goal is to create a seamless framework that benefits both administrators by reducing paperwork and offering clear oversight, as well as volunteers by providing easy scheduling and a supportive environment.</p>
      <hr>
      <h2>Use Case UML</h2>
      <img src="https://github.com/user-attachments/assets/a771f10b-1dd6-4b09-909f-6ee690fde16e" alt="Use Case Diagram" border="0">
      <ol>
         <li><strong>Authenticate User</strong></li>
         <li><strong>Manage Volunteers</strong>
            <br><em>&lt;&lt;include&gt;&gt;</em> → <strong>Add Volunteer</strong>
            <br><em>&lt;&lt;extend&gt;&gt;</em> → <strong>Track Attendance</strong>
         </li>
         <li><strong>Manage Calendar</strong>
            <br><em>&lt;&lt;include&gt;&gt;</em> → <strong>Add External Group</strong>
         </li>
         <li><strong>Manage Residents</strong></li>
         <li><strong>Manage Matching Rules</strong></li>
         <li><strong>Generate Reports</strong></li>
         <li><strong>Manage Appointments</strong>
            <br><em>&lt;&lt;include&gt;&gt;</em> → <strong>AI Skill Matching</strong>
         </li>
         <li><strong>Confirm Attendance</strong></li>
      </ol>
      <hr>
      <h2>Actors</h2>
      <h3>Volunteer</h3>
      <ul>
         <li>Securely log in with valid credentials.</li>
         <li>Access a calendar to view and choose available slots.</li>
         <li>Schedule and manage their own appointments.</li>
         <li>Automatically assigned to the most suitable volunteer tasks based on their skills.</li>
         <li>Confirm attendance on the day of service.</li>
         <li>Review assigned sessions to stay informed and prepared.</li>
      </ul>
      <h3>Manager</h3>
      <ul>
         <li>Maintain the volunteer database (add, update, remove volunteers).</li>
         <li>Configure and update the calendar for events and appointments.</li>
         <li>Track and verify volunteer attendance.</li>
         <li>Manage resident data to assign volunteers effectively.</li>
         <li>Generate reports and monitor volunteer engagement trends.</li>
      </ul>
      <h3>DB</h3>
      <p>Stores and retrieves all essential system data, including volunteer information, appointments, attendance records, and resident profiles. The system's components interact with the DB to insert, update, or query data as needed.</p>
      <hr>
      <h2>Use Case Templates</h2>
      <h3>Use Case 1: Authenticate User</h3>
      <ul>
         <li><strong>Use Case ID:</strong> UC-01</li>
         <li><strong>Description:</strong> Allows volunteers and managers to securely access the system with distinct roles.</li>
         <li><strong>Actors:</strong> Volunteer, Manager, System</li>
         <li>
            <strong>Preconditions:</strong>
            <ol>
               <li>The user have valid credentials.</li>
               <li>The system is online and responsive.</li>
            </ol>
         </li>
         <li>
            <strong>Postconditions:</strong>
            <ol>
               <li>The user gains access to the relevant dashboard (Volunteer or Manager).</li>
            </ol>
         </li>
         <li>
            <strong>Main Flow:</strong>
            <ol>
               <li>The user navigates to the login page and enters their credentials.</li>
               <li>The system verifies the credentials and determines the user's role.</li>
               <li>The user is redirected to the correct dashboard.</li>
            </ol>
         </li>
         <li>
            <strong>Alternative Flows:</strong>
            <ul>
               <li>If using code-based login, the system sends a one-time code via the selected channel. The user enters the code to authenticate and access their dashboard.</li>
            </ul>
         </li>
         <li>
            <strong>Exceptions:</strong>
            <ul>
               <li><strong>Invalid Credentials:</strong> The system displays an error message and prompts the user to retry.</li>
               <li><strong>Multiple Failed Attempts:</strong> The system may temporarily lock the account to prevent unauthorized access.</li>
            </ul>
         </li>
      </ul>
      <hr>
      <h3>Use Case 2: Manage Volunteers</h3>
      <ul>
         <li><strong>Use Case ID:</strong> UC-02</li>
         <li><strong>Description:</strong> Enables managers to maintain volunteer records, including updates and removals, in one centralized location.</li>
         <li><strong>Actors:</strong> Manager, System</li>
         <li>
            <strong>Preconditions:</strong>
            <ol>
               <li>The manager is authenticated.</li>
               <li>An existing database of volunteers is available.</li>
            </ol>
         </li>
         <li>
            <strong>Postconditions:</strong>
            <ol>
               <li>Volunteer records accurately reflect any changes made by the manager.</li>
            </ol>
         </li>
         <li>
            <strong>Main Flow:</strong>
            <ol>
               <li>The manager opens the volunteer management interface.</li>
               <li>The system displays the list of current volunteers.</li>
               <li>The manager chooses an action: edit or remove a volunteer profile.</li>
               <li>The system validates and applies the changes.</li>
            </ol>
         </li>
         <li>
            <strong>Alternative Flows:</strong>
            <ul>
               <li>The manager performs a bulk update to edit details for multiple volunteers at once.</li>
               <li>The manager filters the volunteer list by role, availability, or status to quickly locate specific profiles.</li>
            </ul>
         </li>
         <li>
            <strong>Exceptions:</strong>
            <ul>
               <li><strong>Database Connection Failure:</strong> If the system cannot connect to the database, the manager is blocked from making any updates until the issue is resolved.</li>
               <li><strong>Volunteer Linked to Upcoming Appointments:</strong> If the volunteer is associated with upcoming appointments, the system prevents removal and prompts the manager to reassign or cancel those sessions first.</li>
            </ul>
         </li>
      </ul>
      <hr>
      <h3>Use Case 3: Add Volunteer</h3>
      <ul>
         <li><strong>Use Case ID:</strong> UC-03</li>
         <li><strong>Description:</strong> Creates a brand‐new volunteer profile in the system. This use case is included by Manage Volunteers whenever a manager chooses to add a new volunteer.</li>
         <li><strong>Actors:</strong> Manager, System</li>
         <li>
            <strong>Preconditions:</strong>
            <ol>
               <li>The manager is authenticated.</li>
            </ol>
         </li>
         <li>
            <strong>Postconditions:</strong>
            <ol>
               <li>A new volunteer record is stored in the system's database.</li>
            </ol>
         </li>
         <li>
            <strong>Main Flow:</strong>
            <ol>
               <li>The manager selects "Add Volunteer" from the volunteer management interface.</li>
               <li>The system prompts for personal details (name, contact info, etc.).</li>
               <li>The manager submits the details.</li>
               <li>The system validates the data and creates the new record.</li>
            </ol>
         </li>
         <li>
            <strong>Alternative Flows:</strong>
            <ul>
               <li>The manager uses a "quick add" mode to enter only essential information, allowing the profile to be completed later.</li>
               <li>The manager pre-fills volunteer details by importing data from a trusted source (e.g., an external form or CSV upload).</li>
            </ul>
         </li>
         <li>
            <strong>Exceptions:</strong>
            <ul>
               <li><strong>Database Error:</strong> If the system fails to save the new record, an error message is shown and the action is aborted.</li>
               <li><strong>Validation Failure:</strong> If required fields are incomplete or contain invalid input, the system highlights the errors and prompts for correction.</li>
            </ul>
         </li>
      </ul>
      <hr>
      <h3>Use Case 4: Track Attendance</h3>
      <ul>
         <li><strong>Use Case ID:</strong> UC-04</li>
         <li><strong>Description:</strong> Allows managers to oversee volunteer attendance records, reviewing and updating them as needed for accuracy.</li>
         <li><strong>Actors:</strong> Manager, System</li>
         <li>
            <strong>Preconditions:</strong>
            <ol>
               <li>The manager is authenticated.</li>
               <li>Volunteer attendance data exists in the system.</li>
            </ol>
         </li>
         <li>
            <strong>Postconditions:</strong>
            <ol>
               <li>The manager has viewed the attendance logs and can make corrections if necessary.</li>
            </ol>
         </li>
         <li>
            <strong>Main Flow:</strong>
            <ol>
               <li>The manager accesses the "Attendance" section.</li>
               <li>The system displays attendance records for all volunteers or for a specific date range.</li>
               <li>The manager reviews these records, verifying if they match actual participation.</li>
               <li>The manager updates a volunteer's status (present, absent, late) when discrepancies are found.</li>
            </ol>
         </li>
         <li>
            <strong>Alternative Flows:</strong>
            <ul>
               <li>The manager refines the search to view only a subset of attendance entries.</li>
               <li>The manager adds notes or reasons (e.g., "excused absence", "approved late arrival") when editing specific records for future reference.</li>
            </ul>
         </li>
         <li>
            <strong>Exceptions:</strong>
            <ul>
               <li><strong>Incorrect Input:</strong> If the manager enters an invalid or conflicting status, the system highlights the issue and prompts for correction.</li>
            </ul>
         </li>
      </ul>
      <hr>
      <h3>Use Case 5: Manage Calendar</h3>
      <ul>
         <li><strong>Use Case ID:</strong> UC-05</li>
         <li><strong>Description:</strong> Allows managers to set up or modify events on a shared calendar.</li>
         <li><strong>Actors:</strong> Manager, System</li>
         <li>
            <strong>Preconditions:</strong>
            <ol>
               <li>The manager is authenticated.</li>
               <li>The calendar system is accessible.</li>
            </ol>
         </li>
         <li>
            <strong>Postconditions:</strong>
            <ol>
               <li>The calendar accurately displays any new, modified, or removed events.</li>
            </ol>
         </li>
         <li>
            <strong>Main Flow:</strong>
            <ol>
               <li>The manager opens the "Calendar" management section.</li>
               <li>The system shows current calendar entries.</li>
               <li>The manager creates a new event or modifies/removes an existing one.</li>
               <li>The system updates the calendar records, making changes visible to all relevant users.</li>
            </ol>
         </li>
         <li>
            <strong>Alternative Flows:</strong>
            <ul>
               <li>The manager duplicates an existing event to quickly create a similar one with slight modifications.</li>
            </ul>
         </li>
         <li>
            <strong>Exceptions:</strong>
            <ul>
               <li><strong>Database Error:</strong> If the calendar database is offline or unresponsive, the system blocks updates and displays an error message.</li>
            </ul>
         </li>
      </ul>
      <hr>
      <h3>Use Case 6: Manage Residents</h3>
      <ul>
         <li><strong>Use Case ID:</strong> UC-06</li>
         <li><strong>Description:</strong> Manages resident data, allowing the manager to add, update, or remove resident profiles to facilitate volunteer assignments.</li>
         <li><strong>Actors:</strong> Manager, System</li>
         <li>
            <strong>Preconditions:</strong>
            <ol>
               <li>The manager is authenticated.</li>
            </ol>
         </li>
         <li>
            <strong>Postconditions:</strong>
            <ol>
               <li>Resident records are accurately updated reflecting any changes.</li>
            </ol>
         </li>
         <li>
            <strong>Main Flow:</strong>
            <ol>
               <li>The manager accesses the resident management interface.</li>
               <li>The system displays current resident entries.</li>
               <li>The manager creates, edits, or removes a resident record.</li>
               <li>The system validates and applies the changes.</li>
            </ol>
         </li>
         <li>
            <strong>Alternative Flows:</strong>
            <ul>
               <li>The manager applies filters to narrow down the list and simplify record management.</li>
            </ul>
         </li>
         <li>
            <strong>Exceptions:</strong>
            <ul>
               <li><strong>Database Error:</strong> If resident data cannot be retrieved or updated, the system alerts the manager and halts the operation.</li>
               <li><strong>System Crash:</strong> If the system fails during editing or saving, unsaved changes are lost and must be re-entered after recovery.</li>
            </ul>
         </li>
      </ul>
      <hr>
      <h3>Use Case 7: Manage Matching Rules</h3>
      <ul>
         <li><strong>Use Case ID:</strong> UC-07</li>
         <li><strong>Description:</strong> Allows managers to configure or adjust AI parameters for volunteer-resident matching.</li>
         <li><strong>Actors:</strong> Manager, System</li>
         <li>
            <strong>Preconditions:</strong>
            <ol>
               <li>The manager is authenticated.</li>
               <li>A functional AI matching component exists in the system.</li>
            </ol>
         </li>
         <li>
            <strong>Postconditions:</strong>
            <ol>
               <li>Updated matching settings take effect for subsequent volunteer-resident pairings.</li>
            </ol>
         </li>
         <li>
            <strong>Main Flow:</strong>
            <ol>
               <li>The manager opens the manage matching rules interface.</li>
               <li>The system displays current matching rules (e.g., skill priorities, resident preferences).</li>
               <li>The manager adjusts weights or toggles matching filters.</li>
               <li>The system validates and saves these changes for future matching operations.</li>
            </ol>
         </li>
         <li>
            <strong>Alternative Flows:</strong>
            <ul>
               <li> The manager restores default matching parameters using the "Revert to Default" option.</li>
            </ul>
         </li>
         <li>
            <strong>Exceptions:</strong>
            <ul>
               <li><strong>AI Engine Failure:</strong> If the AI engine is temporarily unavailable, the system disables changes and prompts the manager to try again later.</li>
               <li><strong>Configuration Error:</strong> If the new settings contain invalid data (e.g., negative weight factors or incompatible filters), the system rejects them and displays an error message.</li>
            </ul>
         </li>
      </ul>
      <hr>
      <h3>Use Case 8: Generate Reports</h3>
      <ul>
         <li><strong>Use Case ID:</strong> UC-08</li>
         <li><strong>Description:</strong> Creates simple reports on attendance, volunteer hours, and appointment stats to help managers make decisions.</li>
         <li><strong>Actors:</strong> Manager, System</li>
         <li>
            <strong>Preconditions:</strong>
            <ol>
               <li>The manager is authenticated.</li>
            </ol>
         </li>
         <li>
            <strong>Postconditions:</strong>
            <ol>
               <li>A comprehensive or specialized report is generated, viewable on-screen or exportable.</li>
            </ol>
         </li>
         <li>
            <strong>Main Flow:</strong>
            <ol>
               <li>The manager accesses the "Generate Reports" feature.</li>
               <li>The system prompts for report criteria (date ranges, volunteer names, etc.).</li>
               <li>The manager selects desired filters and requests the report.</li>
               <li>The system compiles and presents the final report.</li>
            </ol>
         </li>
         <li>
            <strong>Alternative Flows:</strong>
            <ul>
               <li>The manager adjusts or refines the selected filters after previewing initial results to better focus the report.</li>
               <li>The manager chooses to generate multiple reports in sequence using different criteria without leaving the report module.</li>
            </ul>
         </li>
         <li>
            <strong>Exceptions:</strong>
            <ul>
               <li><strong>Insufficient Data:</strong> If no records match the selected criteria, the system informs the manager that no results are available.</li>
               <li><strong>Export Failure:</strong> If report export fails (e.g., PDF or Excel generation), the system provides an error message and offers retry.</li>
            </ul>
         </li>
      </ul>
      <hr>
      <h3>Use Case 9: Manage Appointments</h3>
      <ul>
         <li><strong>Use Case ID:</strong> UC-09</li>
         <li><strong>Description:</strong> Enables volunteers to schedule, review, and modify sessions, ensuring that appointments align with resident needs and volunteer availability.</li>
         <li><strong>Actors:</strong> Volunteer, System</li>
         <li>
            <strong>Preconditions:</strong>
            <ol>
               <li>The volunteer is authenticated.</li>
               <li>Calendar data is accessible.</li>
            </ol>
         </li>
         <li>
            <strong>Postconditions:</strong>
            <ol>
               <li>The appointment schedule accurately reflects newly created or modified sessions.</li>
            </ol>
         </li>
         <li>
            <strong>Main Flow:</strong>
            <ol>
               <li>The volunteer accesses the appointment management interface to view available time slots.</li>
               <li>The volunteer selects a desired slot and submits a booking request.</li>
               <li>The system validates scheduling constraints and confirms the appointment.</li>
               <li>The confirmed session appears in the volunteer's calendar.</li>
            </ol>
         </li>
         <li>
            <strong>Alternative Flows:</strong>
            <ul>
               <li>The volunteer books multiple sessions at once by selecting several time slots before submitting the request. The system confirms all valid sessions and adds them to the calendar.</li>
               <li>The volunteer chooses to modify an existing appointment instead of creating a new one. The system displays the current session, and after the user makes changes, it updates the appointment accordingly.</li>
            </ul>
         </li>
         <li>
            <strong>Exceptions:</strong>
            <ul>
               <li><strong>System Timeout:</strong> If the system times out during the booking process, the volunteer is prompted to retry the operation.</li>
               <li><strong>Incomplete Volunteer Profile:</strong> If the volunteer's profile lacks required information (e.g., availability), the system prompts the volunteer to update their profile before proceeding with the booking.</li>
            </ul>
         </li>
      </ul>
      <hr>
      <h3>Use Case 10: AI Skill Matching</h3>
      <ul>
         <li><strong>Use Case ID:</strong> UC-10</li>
         <li><strong>Description:</strong> Uses automated algorithms to match volunteers skills and preferences with resident needs. This use case is included within Manage Appointments.</li>
         <li><strong>Actors:</strong> System</li>
         <li>
            <strong>Preconditions:</strong>
            <ol>
               <li>Volunteer skill data and resident preferences are available.</li>
               <li>The AI module is operational.</li>
            </ol>
         </li>
         <li>
            <strong>Postconditions:</strong>
            <ol>
               <li>The system enforces an optimal volunteer-resident pairing if sufficient data is provided.</li>
            </ol>
         </li>
         <li>
            <strong>Main Flow:</strong>
            <ol>
               <li>Upon appointment request, the system retrieves volunteer and resident data.</li>
               <li>The AI engine calculates compatibility based on matching rules.</li>
               <li>The system finalizes the assignment or recommends a specific match.</li>
            </ol>
         </li>
         <li>
            <strong>Alternative Flows:</strong>
            <ul>
               <li>The system selects volunteers based on secondary factors such as recent activity or workload balance.</li>
               <li>The system relaxes non-essential constraints (e.g., less critical skills) to identify the best available match and maintain coverage.</li>
            </ul>
         </li>
         <li>
            <strong>Exceptions:</strong>
            <ul>
               <li><strong>Partial or Incomplete Data:</strong> If either the volunteer or resident profile data is incomplete, the AI engine performs a best-effort match using the available information.</li>
               <li><strong>Manual Override by Manager:</strong> If the AI-generated suggestion is deemed unsuitable, a manager may override the recommendation and assign a volunteer manually.</li>
               <li><strong>AI Engine Failure:</strong> If the AI module encounters an error or becomes unresponsive, the system logs the failure and reverts to manual assignment.</li>
            </ul>
         </li>
      </ul>
      <hr>
      <h3>Use Case 11: Confirm Attendance</h3>
      <ul>
         <li><strong>Use Case ID:</strong> UC-11</li>
         <li><strong>Description:</strong> Lets volunteers formally confirm they have arrived for a scheduled session, immediately updating the attendance record.</li>
         <li><strong>Actors:</strong> Volunteer, System</li>
         <li>
            <strong>Preconditions:</strong>
            <ol>
               <li>The volunteer is authenticated.</li>
               <li>A valid appointment for the current day exists.</li>
            </ol>
         </li>
         <li>
            <strong>Postconditions:</strong>
            <ol>
               <li>The volunteer's attendance is marked as "present".</li>
            </ol>
         </li>
         <li>
            <strong>Main Flow:</strong>
            <ol>
               <li>The volunteer logs into their dashboard on the day of service.</li>
               <li>The system lists scheduled sessions for that day with a "Confirm Attendance" option.</li>
               <li>The volunteer clicks confirm.</li>
               <li>The system updates the attendance record to "present".</li>
            </ol>
         </li>
         <li>
            <strong>Alternative Flows:</strong>
            <ul>
               <li>If the volunteer confirms attendance after the scheduled start time, the system records their status as "late".</li>
            </ul>
         </li>
         <li>
            <strong>Exceptions:</strong>
            <ul>
               <li><strong>Network Outage:</strong> The volunteer cannot confirm attendance until connectivity is restored.</li>
               <li><strong>Missing Appointment Data:</strong> If the scheduled session is not found, the system notifies the volunteer and prompts them to contact the manager.</li>
            </ul>
         </li>
      </ul>
      <hr>
      <h3>Use Case 12: Add External Group</h3>
      <ul>
         <li><strong>Use Case ID:</strong> UC-12</li>
         <li><strong>Description:</strong> Allows managers to record a one-time external group visit without requiring volunteer accounts, by linking the group to a scheduled appointment for documentation and reporting purposes. This use case is included within Manage Calendar.</li>
         <li><strong>Actors:</strong> Manager, System</li>
         <li>
            <strong>Preconditions:</strong> 
            <ol>
               <li>The manager is authenticated.</li>
               <li>A calendar slot or appointment has been created for the scheduled session.</li>
            </ol>
         </li>
         <li>
            <strong>Postconditions:</strong> 
            <ol>
               <li>An external group record is stored and linked to a specific appointment.</li>
               <li>Relevant data (contact person, purpose, number of participants, etc.) is available for future reports.</li>
            </ol>
         </li>
         <li>
            <strong>Main Flow:</strong> 
            <ol>
               <li>The manager accesses the "Manage Calendar" interface.</li>
               <li>The manager selects an existing appointment or creates a new one for the group visit.</li>
               <li>The manager marks the appointment as a "One Time External Group" and enters the required external group details.</li>
               <li>The system saves the appointment and creates a linked external group record.</li>
            </ol>
         </li>
         <li>
            <strong>Alternative Flows:</strong> 
            <ul>
               <li>The manager adds extra notes or context for internal use (e.g., department visited, type of activity).</li>
            </ul>
         </li>
         <li>
            <strong>Exceptions:</strong> 
            <ul>
               <li><strong>Missing Appointment:</strong> If no appointment is selected, the system prompts the manager to create or choose one before continuing.</li>
               <li><strong>Validation Failure:</strong> If required fields (e.g., group name, contact phone number) are missing, the system highlights the issue and prevents submission.</li>
            </ul>
         </li>
      </ul>
      <hr>
      <h2>Functional Requirements</h2>
      <ol>
         <li>The system shall allow volunteers and managers to sign in with distinct roles.</li>
         <li>The system shall provide optimized volunteer-resident pairing based on configured rules.</li>
         <li>Volunteers shall be able to view and schedule volunteer sessions via an interactive calendar.</li>
         <li>Managers shall generate detailed reports covering attendance, scheduling, and volunteer activity.</li>
         <li>Attendance tracking shall be supported automatically (through volunteer confirmation) and manually (by managers).</li>
      </ol>
      <hr>
      <h2>Non‐Functional Requirements</h2>
      <ol>
         <li><strong>Performance:</strong> Common actions (login, scheduling, report generation) must complete within 2 seconds for at least 95% of user requests.</li>
         <li>
            <strong>Security:</strong>
            <ul>
               <li>The system shall lock the user's account after 10 consecutive failed login attempts.</li>
               <li>Passwords must meet a minimum complexity (e.g., 12 characters, at least 1 uppercase, 1 digit).</li>
            </ul>
         </li>
         <li><strong>Availability:</strong> The system must maintain at least 99% uptime each month, with weekly verified data backups.</li>
         <li>
            <strong>Usability:</strong>
            <ul>
               <li><strong>Volunteer Scheduling Flow:</strong> Must require no more than 3 clicks from the volunteer's dashboard to schedule a session.</li>
            </ul>
         </li>
         <li><strong>Scalability:</strong> The system shall support up to 2,000 active volunteers and 500 concurrent sessions with no significant drop in performance (under 2‐second response time).</li>
      </ol>
      <hr>
      <h2>Risk Assessment</h2>
      <table style="border-collapse: collapse; width: 100%; font-family: Arial, sans-serif; margin: 20px 0;">
         <thead style="background-color: #f4f4f4;">
            <tr>
               <th style="border: 1px solid #ddd; padding: 10px; text-align: left;">Sort by priority</th>
               <th style="border: 1px solid #ddd; padding: 10px; text-align: left;">Description of Risk</th>
               <th style="border: 1px solid #ddd; padding: 10px; text-align: left;">Owner</th>
               <th style="border: 1px solid #ddd; padding: 10px; text-align: left;">Possible Impact</th>
               <th style="border: 1px solid #ddd; padding: 10px; text-align: center;">Prob (%)</th>
               <th style="border: 1px solid #ddd; padding: 10px; text-align: center;">Impact (L, M, H, VH)</th>
               <th style="border: 1px solid #ddd; padding: 10px; text-align: center;">Risk Code</th>
               <th style="border: 1px solid #ddd; padding: 10px; text-align: left;">Mitigation Plan / Contingency Plan</th>
            </tr>
         </thead>
         <tbody>
            <tr style="background-color: #fff;">
               <td style="border: 1px solid #ddd; padding: 10px;">1</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Incomplete or unclear requirements from stakeholders</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Project Manager</td>
               <td style="border: 1px solid #ddd; padding: 10px;">We might build the wrong features or miss important ones</td>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">70%</td>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Very High</td>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Red</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Talk to the stakeholders early and often, write down their needs clearly, and review them as a team</td>
            </tr>
            <tr style="background-color: #f9f9f9;">
               <td style="border: 1px solid #ddd; padding: 10px;">2</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Team lacks experience with React and Firebase</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Entire Team</td>
               <td style="border: 1px solid #ddd; padding: 10px;">It could take longer to build things or we might get stuck</td>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">50%</td>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">High</td>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Red</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Spend time early learning the basics, share tutorials, and work together on small practice tasks</td>
            </tr>
            <tr style="background-color: #f9f9f9;">
               <td style="border: 1px solid #ddd; padding: 10px;">3</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Conflict or confusion over team roles	</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Entire Team</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Tasks may be missed, or people may do the same work twice</td>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">40%</td>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Medium</td>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Orange</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Define clear roles early, agree on responsibilities in kickoff meeting, use a shared task board</td>
            </tr>
            <tr style="background-color: #fff;">
               <td style="border: 1px solid #ddd; padding: 10px;">4</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Low team engagement or unequal workload	</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Project Manager</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Some people might do most of the work, which isn’t fair or efficient</td>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">30%</td>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Medium</td>
               <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Yellow</td>
               <td style="border: 1px solid #ddd; padding: 10px;">Check in regularly, divide work together during meetings, and help teammates who are falling behind</td>
            </tr>
         </tbody>
      </table>
   </body>
</html>