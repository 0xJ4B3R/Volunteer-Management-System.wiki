<html>
  <body>
    <h1>Volunteer Management System</h1>
    <hr>
    <h2>Introduction</h2>
    <p>This document outlines the strategic objectives, requirements, and use‐case models of the Volunteer Management System for Neveh Horim, a retirement home in Jerusalem. Developed with a focus on scalability, efficiency, and user experience, the system aims to accelerate volunteer onboarding, streamline appointment scheduling, enable AI‐driven skill matching, and produce data‐driven reports to inform managerial decisions. Its goal is to create a seamless framework that benefits both administrators by reducing paperwork and offering clear oversight, as well as volunteers by providing easy scheduling and a supportive environment.</p>
    <hr>
    <h2>Use Case UML</h2>
    <a href="https://ibb.co/0x9PdQD"><img src="https://i.ibb.co/VsCXP3j/Use-Case-Diagram.jpg" alt="Use-Case-Diagram" border="0"></a>
    <ol>
      <li><strong>Authenticate User</strong></li>
      <li><strong>Manage Volunteers</strong>
        <br><em>&lt;&lt;include&gt;&gt;</em> → <strong>Add Volunteer</strong>
        <br><em>&lt;&lt;extend&gt;&gt;</em> → <strong>Track Attendance</strong>
      </li>
      <li><strong>Manage Calendar</strong></li>
      <li><strong>Manage Residents</strong></li>
      <li><strong>Matching Management</strong></li>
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
      <li>Are automatically assigned to the most suitable volunteer tasks based on their skills.</li>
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
      <li><strong>Preconditions:</strong>
        <ol>
          <li>The user have valid credentials.</li>
          <li>The system is online and responsive.</li>
        </ol>
      </li>
      <li><strong>Postconditions:</strong>
        <ol>
          <li>The user gains access to the relevant dashboard (Volunteer or Manager).</li>
        </ol>
      </li>
      <li><strong>Main Flow:</strong>
        <ol>
          <li>The user navigates to the login page and enters their credentials.</li>
          <li>The system verifies the credentials and determines the user's role.</li>
          <li>The user is redirected to the correct dashboard.</li>
        </ol>
      </li>
      <li><strong>Alternative Flows:</strong>
        <ul>
          <li><strong>Invalid Credentials:</strong> The system displays an error message and prompts the user to retry.</li>
        </ul>
      </li>
      <li><strong>Exceptions:</strong>
        <ul>
          <li><strong>Multiple Failed Attempts:</strong> The system may temporarily lock the account to prevent unauthorized access.</li>
          <li><strong>Network or Server Outage:</strong> Users cannot log in until the system is restored.</li>
        </ul>
      </li>
    </ul>
    <hr>
    <h3>Use Case 2: Manage Volunteers</h3>
    <ul>
      <li><strong>Use Case ID:</strong> UC-02</li>
      <li><strong>Description:</strong> Enables managers to maintain volunteer records, including updates and removals, in one centralized location.</li>
      <li><strong>Actors:</strong> Manager, System</li>
      <li><strong>Preconditions:</strong>
        <ol>
          <li>The manager is authenticated with the correct privileges.</li>
          <li>An existing database of volunteers is available.</li>
        </ol>
      </li>
      <li><strong>Postconditions:</strong>
        <ol>
          <li>Volunteer records accurately reflect any changes made by the manager.</li>
        </ol>
      </li>
      <li><strong>Main Flow:</strong>
        <ol>
          <li>The manager opens the volunteer management interface.</li>
          <li>The system displays the list of current volunteers.</li>
          <li>The manager chooses an action: edit or remove a volunteer profile.</li>
          <li>The system validates and applies the changes.</li>
        </ol>
      </li>
      <li><strong>Alternative Flows:</strong>
        <ul>
          <li><strong>Volunteer Tied to Active Sessions:</strong> If the volunteer is associated with upcoming appointments, the manager is prompted to reassign or cancel those sessions before removal.</li>
        </ul>
      </li>
      <li><strong>Exceptions:</strong>
        <ul>
          <li><strong>Database Connection Failure:</strong> The manager cannot proceed with updates until the issue is resolved.</li>
          <li><strong>Data Validation Errors:</strong> The system rejects incomplete or inconsistent volunteer data.</li>
        </ul>
      </li>
    </ul>
    <hr>
    <h3>Use Case 3: Add Volunteer</h3>
    <ul>
      <li><strong>Use Case ID:</strong> UC-03</li>
      <li><strong>Description:</strong> Creates a brand‐new volunteer profile in the system. This use case is included by Manage Volunteers whenever a manager chooses to add a new volunteer.</li>
      <li><strong>Actors:</strong> Manager, System</li>
      <li><strong>Preconditions:</strong>
        <ol>
          <li>The manager is authenticated and has access to the volunteer management interface.</li>
        </ol>
      </li>
      <li><strong>Postconditions:</strong>
        <ol>
          <li>A new volunteer record is stored in the system's database.</li>
        </ol>
      </li>
      <li><strong>Main Flow:</strong>
        <ol>
          <li>The manager selects "Add Volunteer" from the volunteer management interface.</li>
          <li>The system prompts for personal details (name, contact info, etc.).</li>
          <li>The manager submits the details.</li>
          <li>The system validates the data and creates the new record.</li>
        </ol>
      </li>
      <li><strong>Alternative Flows:</strong>
        <ul>
          <li><strong>Duplicate Volunteer:</strong> If the system detects matching data for an existing volunteer, it alerts the manager to avoid duplicates.</li>
        </ul>
      </li>
      <li><strong>Exceptions:</strong>
        <ul>
          <li><strong>Validation Failure:</strong> If key details are missing (e.g., mandatory fields), the manager is prompted to fix the data.</li>
        </ul>
      </li>
    </ul>
    <hr>
    <h3>Use Case 4: Track Attendance</h3>
    <ul>
      <li><strong>Use Case ID:</strong> UC-04</li>
      <li><strong>Description:</strong> Allows managers to oversee volunteer attendance records, reviewing and updating them as needed for accuracy.</li>
      <li><strong>Actors:</strong> Manager, System</li>
      <li><strong>Preconditions:</strong>
        <ol>
          <li>The manager is authenticated.</li>
          <li>Volunteer attendance data exists in the system.</li>
        </ol>
      </li>
      <li><strong>Postconditions:</strong>
        <ol>
          <li>The manager has viewed the attendance logs and can make corrections if necessary.</li>
        </ol>
      </li>
      <li><strong>Main Flow:</strong>
        <ol>
          <li>The manager accesses the "Attendance" section.</li>
          <li>The system displays attendance records for all volunteers or for a specific date range.</li>
          <li>The manager reviews these records, verifying if they match actual participation.</li>
          <li>The manager updates a volunteer's status (present, absent, late) when discrepancies are found.</li>
        </ol>
      </li>
      <li><strong>Alternative Flows:</strong>
        <ul>
          <li><strong>Filter By Volunteer or Date:</strong> The manager refines the search to view only a subset of attendance entries.</li>
          <li><strong>Bulk Action:</strong> If multiple entries need correcting, the manager can apply changes in batches.</li>
        </ul>
      </li>
      <li><strong>Exceptions:</strong>
        <ul>
          <li><strong>Server Delay:</strong> Attendance data might take longer to load if the system is under heavy load.</li>
          <li><strong>Incorrect Manager Input:</strong> If invalid or conflicting statuses are entered, the system prompts for confirmation.</li>
        </ul>
      </li>
    </ul>
    <hr>
    <h3>Use Case 5: Manage Calendar</h3>
    <ul>
      <li><strong>Use Case ID:</strong> UC-05</li>
      <li><strong>Description:</strong> Allows managers to set up or modify events on a shared calendar.</li>
      <li><strong>Actors:</strong> Manager, System</li>
      <li><strong>Preconditions:</strong>
        <ol>
          <li>The manager is authenticated.</li>
          <li>The calendar system is accessible.</li>
        </ol>
      </li>
      <li><strong>Postconditions:</strong>
        <ol>
          <li>The calendar accurately displays any new, modified, or removed events.</li>
        </ol>
      </li>
      <li><strong>Main Flow:</strong>
        <ol>
          <li>The manager opens the "Calendar" management section.</li>
          <li>The system shows current calendar entries.</li>
          <li>The manager creates a new event or modifies/removes an existing one.</li>
          <li>The system updates the calendar records, making changes visible to all relevant users.</li>
        </ol>
      </li>
      <li><strong>Alternative Flows:</strong>
        <ul>
          <li><strong>Conflict Detection:</strong> If the proposed time conflicts with another event or resource, the system notifies the manager to reschedule or override the conflict.</li>
        </ul>
      </li>
      <li><strong>Exceptions:</strong>
        <ul>
          <li><strong>Database Error:</strong> If the calendar database is offline, changes are prevented until restored.</li>
          <li><strong>Unauthorized Changes:</strong> If the manager attempts to alter events they do not have rights to edit, the system denies the request.</li>
        </ul>
      </li>
    </ul>
    <hr>
    <h3>Use Case 6: Manage Residents</h3>
    <ul>
      <li><strong>Use Case ID:</strong> UC-06</li>
      <li><strong>Description:</strong> Manages resident data, allowing the manager to add, update, or remove resident profiles to facilitate volunteer assignments.</li>
      <li><strong>Actors:</strong> Manager, System</li>
      <li><strong>Preconditions:</strong>
        <ol>
          <li>The manager is authenticated with privileges to handle resident information.</li>
        </ol>
      </li>
      <li><strong>Postconditions:</strong>
        <ol>
          <li>Resident records are accurately updated reflecting any changes.</li>
        </ol>
      </li>
      <li><strong>Main Flow:</strong>
        <ol>
          <li>The manager accesses the resident management interface.</li>
          <li>The system displays current resident entries.</li>
          <li>The manager creates, edits, or removes a resident record.</li>
          <li>The system validates and applies the changes.</li>
        </ol>
      </li>
      <li><strong>Alternative Flows:</strong>
        <ul>
          <li><strong>Resident Tied to a Scheduled Session:</strong> Removal is restricted if the resident is currently assigned volunteers. Reassignment or completion of sessions is required.</li>
        </ul>
      </li>
      <li><strong>Exceptions:</strong>
        <ul>
          <li><strong>System Crash:</strong> Any changes in progress are not saved, requiring re-entry after recovery.</li>
        </ul>
      </li>
    </ul>
    <hr>
    <h3>Use Case 7: Matching Management</h3>
    <ul>
      <li><strong>Use Case ID:</strong> UC-07</li>
      <li><strong>Description:</strong> Allows managers to configure or adjust AI parameters for volunteer–resident matching.</li>
      <li><strong>Actors:</strong> Manager, System</li>
      <li><strong>Preconditions:</strong>
        <ol>
          <li>The manager is authenticated.</li>
          <li>A functional AI matching component exists in the system.</li>
        </ol>
      </li>
      <li><strong>Postconditions:</strong>
        <ol>
          <li>Updated matching settings take effect for subsequent volunteer–resident pairings.</li>
        </ol>
      </li>
      <li><strong>Main Flow:</strong>
        <ol>
          <li>The manager opens the matching management interface.</li>
          <li>The system displays current matching rules (e.g., skill priorities, resident preferences).</li>
          <li>The manager adjusts weights or toggles matching filters.</li>
          <li>The system saves these changes for future matching operations.</li>
        </ol>
      </li>
      <li><strong>Alternative Flows:</strong>
        <ul>
          <li><strong>Revert to Default:</strong> The manager can restore original settings if new parameters yield undesirable results.</li>
        </ul>
      </li>
      <li><strong>Exceptions:</strong>
        <ul>
          <li><strong>Configuration Error:</strong> If the new settings contain invalid data (e.g., negative weight factors), the system rejects them and displays an error.</li>
        </ul>
      </li>
    </ul>
    <hr>
    <h3>Use Case 8: Generate Reports</h3>
    <ul>
      <li><strong>Use Case ID:</strong> UC-08</li>
      <li><strong>Description:</strong> Creates simple reports on attendance, volunteer hours, and appointment stats to help managers make decisions.</li>
      <li><strong>Actors:</strong> Manager, System</li>
      <li><strong>Preconditions:</strong>
        <ol>
          <li>The manager is authenticated.</li>
        </ol>
      </li>
      <li><strong>Postconditions:</strong>
        <ol>
          <li>A comprehensive or specialized report is generated, viewable on-screen or exportable.</li>
        </ol>
      </li>
      <li><strong>Main Flow:</strong>
        <ol>
          <li>The manager accesses the "Generate Reports" feature.</li>
          <li>The system prompts for report criteria (date ranges, volunteer names, etc.).</li>
          <li>The manager selects desired filters and requests the report.</li>
          <li>The system compiles and presents the final report.</li>
        </ol>
      </li>
      <li><strong>Alternative Flows:</strong>
        <ul>
          <li>The manager may refine filters to customize the results.</li>
        </ul>
      </li>
      <li><strong>Exceptions:</strong>
        <ul>
          <li><strong>Insufficient Data:</strong> If no records match the selected criteria, the system informs the manager.</li>
          <li><strong>Export Failure:</strong> If report export fails (e.g., PDF generation), the system provides an error message and fallback options.</li>
        </ul>
      </li>
    </ul>
    <hr>
    <h3>Use Case 9: Manage Appointments</h3>
    <ul>
      <li><strong>Use Case ID:</strong> UC-09</li>
      <li><strong>Description:</strong> Allows volunteers to schedule, review, and modify sessions, ensuring that assignments and times align with resident needs and volunteer availability.</li>
      <li><strong>Actors:</strong> Volunteer, System</li>
      <li><strong>Preconditions:</strong>
        <ol>
          <li>The volunteer is authenticated.</li>
          <li>Calendar data are accessible.</li>
        </ol>
      </li>
      <li><strong>Postconditions:</strong>
        <ol>
          <li>The appointment schedule accurately reflects the new or updated sessions.</li>
        </ol>
      </li>
      <li><strong>Main Flow:</strong>
        <ol>
          <li>The user accesses the appointments management interface to view available time slots.</li>
          <li>The user selects a slot and submits a booking request.</li>
          <li>The system checks scheduling constraints and confirms the appointment.</li>
          <li>The user can view the newly scheduled session in their calendar.</li>
        </ol>
      </li>
      <li><strong>Alternative Flows:</strong>
        <ul>
          <li><strong>Conflict with Existing Appointment:</strong> If the selected slot is already taken or overlaps with another session, the system notifies the user and suggests alternatives.</li>
          <li><strong>Manager Scheduling on Behalf of Volunteer:</strong> The manager can assign sessions directly to volunteers, who will be notified accordingly.</li>
        </ul>
      </li>
      <li><strong>Exceptions:</strong>
        <ul>
          <li><strong>System Timeouts:</strong> If the operation times out, the user must retry booking.</li>
          <li><strong>Incomplete Volunteer Profile:</strong> If essential details are missing, the system alerts the user to update their profile.</li>
        </ul>
      </li>
    </ul>
    <hr>
    <h3>Use Case 10: AI Skill Matching</h3>
    <ul>
      <li><strong>Use Case ID:</strong> UC-10</li>
      <li><strong>Description:</strong> Uses automated algorithms to match volunteers skills and preferences with resident needs. This use case is included within Manage Appointments.</li>
      <li><strong>Actors:</strong> System</li>
      <li><strong>Preconditions:</strong>
        <ol>
          <li>Volunteer skill data and resident preferences are available.</li>
          <li>The AI module is operational.</li>
        </ol>
      </li>
      <li><strong>Postconditions:</strong>
        <ol>
          <li>The system enforces an optimal volunteer–resident pairing if sufficient data is provided.</li>
        </ol>
      </li>
      <li><strong>Main Flow:</strong>
        <ol>
          <li>Upon appointment request, the system retrieves volunteer and resident data.</li>
          <li>The AI engine calculates compatibility based on matching rules.</li>
          <li>The system finalizes the assignment or recommends a specific match.</li>
        </ol>
      </li>
      <li><strong>Alternative Flows:</strong>
        <ul>
          <li><strong>Partial Data:</strong> If data is incomplete, a best‐effort match is attempted.</li>
          <li><strong>Manual Override:</strong> A manager can override the AI's suggestion if needed.</li>
        </ul>
      </li>
      <li><strong>Exceptions:</strong>
        <ul>
          <li><strong>AI Engine Error:</strong> If the AI module fails, the system logs an error and may require manual assignment.</li>
        </ul>
      </li>
    </ul>
    <hr>
    <h3>Use Case 11: Confirm Attendance</h3>
    <ul>
      <li><strong>Use Case ID:</strong> UC-11</li>
      <li><strong>Description:</strong> Lets volunteers formally confirm they have arrived for a scheduled session, immediately updating the attendance record.</li>
      <li><strong>Actors:</strong> Volunteer, System</li>
      <li><strong>Preconditions:</strong>
        <ol>
          <li>The volunteer is authenticated.</li>
          <li>A valid appointment for the current day exists.</li>
        </ol>
      </li>
      <li><strong>Postconditions:</strong>
        <ol>
          <li>The volunteer's attendance is marked as "present".</li>
        </ol>
      </li>
      <li><strong>Main Flow:</strong>
        <ol>
          <li>The volunteer logs into their dashboard on the day of service.</li>
          <li>The system lists scheduled sessions for that day with a "Confirm Attendance" option.</li>
          <li>The volunteer clicks confirm.</li>
          <li>The system updates the attendance record to "present".</li>
        </ol>
      </li>
      <li><strong>Alternative Flows:</strong>
        <ul>
          <li><strong>Late Confirmation:</strong> If the volunteer checks in after the scheduled start, the system may record them as "late".</li>
          <li><strong>Early Confirmation:</strong> If the volunteer arrives ahead of schedule, the system records an "on‐time" presence.</li>
        </ul>
      </li>
      <li><strong>Exceptions:</strong>
        <ul>
          <li><strong>Network Outage:</strong> The volunteer cannot confirm attendance until connectivity is restored.</li>
          <li><strong>Incorrect Appointment Data:</strong> If expected session data is missing, the volunteer is advised to contact the manager for resolution.</li>
        </ul>
      </li>
    </ul>
    <hr>
    <h2>Functional Requirements</h2>
    <ol>
      <li>The system shall provide secure login for volunteers and managers.</li>
      <li>Volunteers shall be able to view and schedule volunteer sessions via an interactive calendar.</li>
      <li>AI‐driven skill‐based matching shall offer optimized resident–volunteer pairing.</li>
      <li>Managers shall generate detailed reports covering attendance, scheduling, and volunteer activity.</li>
      <li>Attendance tracking shall be supported automatically (through volunteer confirmation) and manually (by managers).</li>
      <li>The user interface shall be intuitive, facilitating efficient navigation for both volunteers and managers.</li>
    </ol>
    <hr>
    <h2>Non‐Functional Requirements</h2>
    <ol>
      <li><strong>Performance:</strong> Common actions (login, scheduling, report generation) must complete within 2 seconds for at least 90% of user requests.</li>
      <li><strong>Security:</strong> Sensitive data (e.g., passwords, personal details) must be encrypted in transit using TLS 1.2 (or higher).</li>
      <li><strong>Availability:</strong> The system must maintain at least 99% uptime over any given month, with regular data backups verified weekly.</li>
      <li><strong>Usability:</strong>
        <ul>
          <li>Volunteer interfaces shall be mobile‐friendly for basic scheduling and attendance confirmation.</li>
          <li>Manager dashboards shall be optimized for desktop environments.</li>
        </ul>
      </li>
      <li><strong>Scalability:</strong> The architecture must accommodate growth in volunteers, residents, and appointments without major redesigns.</li>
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
		  <td style="border: 1px solid #ddd; padding: 10px;">Unauthorized access due to weak credentials</td>
		  <td style="border: 1px solid #ddd; padding: 10px;">IT Security Team</td>
		  <td style="border: 1px solid #ddd; padding: 10px;">Exposure of resident details and volunteer data, causing reputational damage and privacy issues</td>
		  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">60%</td>
		  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">High</td>
		  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Red</td>
		  <td style="border: 1px solid #ddd; padding: 10px;">Enforce strong password policies, activate multi-factor authentication for manager accounts, and monitor attempted logins for anomalous activity</td>
		</tr>
		<tr style="background-color: #f9f9f9;">
		  <td style="border: 1px solid #ddd; padding: 10px;">2</td>
		  <td style="border: 1px solid #ddd; padding: 10px;">Inaccurate or corrupted database entries (data integrity loss)</td>
		  <td style="border: 1px solid #ddd; padding: 10px;">Infrastructure Engineer</td>
		  <td style="border: 1px solid #ddd; padding: 10px;">Loss of volunteer profiles, resident info, or attendance logs, leading to scheduling disruptions</td>
		  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">40%</td>
		  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">High</td>
		  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Red</td>
		  <td style="border: 1px solid #ddd; padding: 10px;">Regularly validate data integrity, implement transaction logs, schedule automated consistency checks; maintain versioned backups for easy rollback</td>
		</tr>
		<tr style="background-color: #f9f9f9;">
		  <td style="border: 1px solid #ddd; padding: 10px;">3</td>
		  <td style="border: 1px solid #ddd; padding: 10px;">Extended system downtime (e.g., server outages or crashes)</td>
		  <td style="border: 1px solid #ddd; padding: 10px;">DevOps Team</td>
		  <td style="border: 1px solid #ddd; padding: 10px;">Missed appointments, inability to confirm attendance, and diminished confidence in the platform</td>
		  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">35%</td>
		  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">High</td>
		  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Orange</td>
		  <td style="border: 1px solid #ddd; padding: 10px;">Implement load balancing, maintain failover servers, and schedule maintenance during off-peak hours with clear notifications to managers and volunteers</td>
		</tr>
		<tr style="background-color: #fff;">
		  <td style="border: 1px solid #ddd; padding: 10px;">4</td>
		  <td style="border: 1px solid #ddd; padding: 10px;">AI matching inaccuracy</td>
		  <td style="border: 1px solid #ddd; padding: 10px;">AI Specialist</td>
		  <td style="border: 1px solid #ddd; padding: 10px;">Incorrect volunteer–resident assignments cause dissatisfaction, reduced engagement, and wasted effort</td>
		  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">30%</td>
		  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Medium</td>
		  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Yellow</td>
		  <td style="border: 1px solid #ddd; padding: 10px;">Continuously refine matching algorithms with real usage data, gather feedback from managers, and provide an override mechanism for manual reassignments</td>
		</tr>
	  </tbody>
	</table>
  </body>
</html>