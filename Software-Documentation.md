# Software Documentation: Neveh Horim Volunteer Management System

## 1. Introduction

**Purpose**: The Volunteer Management System is a comprehensive web application designed to facilitate and coordinate volunteer activities at Neveh Horim, an elderly home in Jerusalem. The system streamlines the process of managing volunteers and residents, managing appointments, tracking attendance, generating reports, and matching volunteers with elderly residents to enhance the quality of their life through meaningful volunteer interactions.

**Target Audience**: 
- **Primary**: Managers at Neveh Horim who oversee volunteer operations
- **Secondary**: Volunteers who participate in activities and need to manage their schedules
- **Tertiary**: Elderly residents (indirect users) who benefit from volunteer interactions

## 2. System Requirements

### Software Requirements
- **Browser**: Modern web browser with JavaScript enabled
- **Internet**: Stable internet connection for real-time data synchronization
- **Programming Languages**: The system is built using React, TypeScript, and JavaScript, but no programming knowledge is required for end users

## 3. Installation Instructions

**Access**: The system is a web-based application accessible through any modern web browser. No installation is required on user devices.

**URL**: https://volunteer-management-system-jr.web.app/

**Special Instructions**: 
- First-time users will receive login credentials from the system administrator
- The system supports both Hebrew (RTL) and English (LTR) languages

**For Local Installation (Optional)**:
- If you prefer to run the system locally on your own servers instead of using the web version, please refer to the README.md file in the project repository
- The README contains detailed instructions for setting up the development environment, installing dependencies, and running the project locally

## 4. User Guide

### Manager Role (Primary Administrator)

#### Dashboard Management (`/manager`)

**Purpose**: Central overview of all volunteer activities and system statistics

**Key Actions for Maintenance**:
1. **Monitor Daily Statistics**:
   - View today's scheduled sessions
   - Check unconfirmed sessions count
   - Monitor volunteer attendance
   - Review pending volunteer requests

2. **Quick Actions**:
   - Click "Add Volunteer" to create new volunteer accounts
   - Click "Add Resident" to register new residents
   - Click "Add Session" to schedule new activities
   - Click "Generate Report" to create activity reports

3. **Real-time Monitoring**:
   - View volunteer activity charts
   - Monitor session completion rates
   - Track volunteer hours and engagement

**Screenshots**:
<img src="https://github.com/user-attachments/assets/64c337f4-0802-4519-9636-9ba0e6b652a9" />
<img src="https://github.com/user-attachments/assets/1d9e82d8-db4c-4eb5-8a53-c2c2f5870fe8" />

#### Calendar & Session Management (`/manager/calendar`)

**Purpose**: Comprehensive calendar interface for creating, managing, and approving volunteer sessions

**Step-by-step Maintenance Instructions**:

1. **Calendar Navigation**:
   - Switch between Month, Week, and Day views using the view tabs
   - Navigate between periods using arrow buttons
   - Click "Today" to return to current date
   - Use status filter to show All Sessions, Open, Full, or Canceled sessions

2. **Creating New Sessions**:
   - Click "New Session" button
   - Fill in session details:
     - **Date**: Select session date
     - **Time**: Choose start and end times (or use preset periods: Morning, Afternoon, Evening)
     - **Session Category**: Select from Music, Gardening, Beading, Art, Baking, or None
     - **Max Capacity**: Set maximum number of volunteers
     - **Custom Session**: Enable for custom time slots with custom labels
     - **Notes**: Add session description or special instructions
   - **External Groups**: Create sessions for external group visits with contact details
   - **Recurring Sessions**: Set up daily/weekly/monthly recurring patterns
   - **Assign Volunteers/Residents**: Pre-assign participants for immediate sessions
   - Click "Create Session" to save

3. **Managing Existing Sessions**:
   - Click on any session block to view details
   - Edit session information, time, capacity, or category
   - Change session status (Open, Full, Canceled)
   - Add or remove assigned volunteers and residents
   - Update session notes
   - Delete individual sessions or entire recurring series

4. **Handling Volunteer Requests**:
   - View pending volunteer requests in the "Pending" tab
   - Review each request with volunteer details and match scores
   - Approve or reject requests with optional rejection reasons
   - Monitor session capacity when approving requests

5. **External Group Management**:
   - Create sessions for external group visits
   - Include group contact information and visit purpose
   - Set participant count and assigned department
   - Add activity content and special notes
   - Track external group attendance separately

6. **Session Status Management**:
   - **Open**: Sessions accepting volunteer requests
   - **Full**: Sessions at maximum capacity
   - **Canceled**: Canceled sessions (can be deleted)

7. **Recurring Session Management**:
   - Create daily or weekly or monthly recurring sessions
   - Set specific days of the week for recurring patterns
   - Set end date for recurring series
   - Delete future recurring sessions while keeping past ones

**Screenshots**:
<img src="https://github.com/user-attachments/assets/5cf7180f-f6b6-4b53-aea4-e7bc6f9a2960" />
<img src="https://github.com/user-attachments/assets/eb371ea1-29d9-4746-813b-d4e0777e9158" />
<img src="https://github.com/user-attachments/assets/131f1a4f-4aad-407f-9030-7de8214bfdb3" />
<img src="https://github.com/user-attachments/assets/e99de760-c714-4396-9e3c-8a66ddcdd3c0" />

#### Appointment Management (`/manager/appointments`)

**Purpose**: View, manage, and track all appointments and attendance records

**Step-by-step Maintenance Instructions**:

1. **Filtering Appointments**:
   - Use tabs to filter by: All, Today, Upcoming, Past, Canceled, or Specific Date
   - Select date range using the calendar picker for specific date filtering
   - Clear date range to return to general view

2. **Viewing Appointment Details**:
   - Click "View Details" on any appointment card
   - Review session information (date, time, participants)
   - Check appointment status (Upcoming, In Progress, Completed, Canceled)
   - View external group details if applicable
   - Add or edit appointment notes

3. **Managing Appointment Status**:
   - Change appointment status using the dropdown in details view
   - Valid status transitions: Upcoming → In Progress → Completed
   - Cancel appointments when needed
   - Status changes are automatically validated based on appointment timing

4. **Tracking Attendance**:
   - Click "Track Attendance" button (only available for completed appointments)
   - Mark each participant as Present, Late, or Absent
   - Add notes for attendance records
   - Save attendance changes to update volunteer statistics

5. **Managing External Groups**:
   - View external group details including contact information
   - Review group purpose and activity content
   - Check assigned department and participant count

6. **Deleting Appointments**:
   - Delete canceled appointments to clean up records
   - Confirmation dialog prevents accidental deletions
   - Deletion removes appointment and associated calendar slot

**Screenshots**:
<img src="https://github.com/user-attachments/assets/ca1ddfe5-f28e-4964-97e3-50a01cce68dd" />
<img src="https://github.com/user-attachments/assets/f5e82754-1d84-4c81-b6e8-495a59e670b6" />
<img src="https://github.com/user-attachments/assets/fe134da0-491a-450f-a732-eb9318bad52f" />

#### Volunteer Management (`/manager/volunteers`)

**Purpose**: Comprehensive volunteer lifecycle management with user account creation and engagement tracking

**Step-by-step Maintenance Instructions**:

1. **Adding New Volunteers**:
   - Click "Add Volunteer" button
   - Fill in required information:
     - **Full Name**: Enter volunteer's full name (supports Hebrew and English)
     - **Phone Number**: Contact number (validates Israeli phone formats)
     - **Birth Date**: Select birth date (must be at least 16 years old)
     - **Gender**: Select Male or Female
   - Add optional information:
     - **Languages**: Select from 50+ languages (Hebrew, Arabic, English, etc.)
     - **Skills**: Choose from 60+ skills (Teaching, Leadership, Technology, etc.)
     - **Hobbies**: Select from 45+ hobbies (Reading, Music, Gardening, etc.)
     - **Group Affiliation**: Enter any group or organization affiliation
     - **Matching Preference**: One-on-One, Group Activity, or No Preference
     - **Reason for Volunteering**: Scholarship, Community Service, Personal Interest, or Other
     - **Availability**: Set weekly schedule preferences (Morning/Afternoon/Evening)
     - **Notes**: Add special considerations or background information
   - Click "Create Volunteer"
   - System automatically generates unique username and default password "Welcome123!"
   - Creates both user account and volunteer profile simultaneously

2. **Managing Existing Volunteers**:
   - **Search**: Use search bar to find volunteers by name
   - **Sort**: Sort by name, age, join date, total hours, or sessions
   - **Filter**: Filter by status (All, Active, Inactive) or use advanced filters
   - **View Modes**: Switch between List and Grid views
   - **Edit**: Click edit icon to modify any volunteer information

3. **Advanced Filtering**:
   - Click "More Filters" for detailed filtering options:
     - Age range filtering
     - Total hours range
     - Total sessions range
     - Join date range
   - Apply multiple filters simultaneously
   - Reset filters to clear all selections

4. **Bulk Operations**:
   - Select multiple volunteers using checkboxes
   - Perform bulk actions:
     - **Activate**: Enable multiple volunteers at once
     - **Deactivate**: Disable multiple volunteers
     - **Delete**: Remove multiple volunteers (only if no sessions recorded)
   - Export selected volunteers to CSV

5. **Data Import/Export**:
   - **Export**: Download volunteer data as CSV file with proper Hebrew encoding
   - **Import**: Upload CSV file with new volunteers
   - **Sample File**: Download template CSV for proper import format
   - **Validation**: System validates data format and required fields
   - **Bilingual Support**: Handles Hebrew and English data seamlessly
   - **Automatic Account Creation**: Import creates both user accounts and volunteer profiles

6. **User Account Management**:
   - **Username Generation**: System automatically generates unique usernames
   - **Password Management**: Default password "Welcome123!" with secure hashing
   - **Account Status**: Sync volunteer status with user account access
   - **Password Updates**: Change passwords during volunteer editing
   - **Account Security**: Secure password validation and storage

7. **Volunteer Status Management**:
   - **Active**: Volunteers available for session participation
   - **Inactive**: Volunteers temporarily unavailable (cannot log in)
   - **Delete**: Remove volunteers (only allowed if no sessions recorded)

**Screenshots**:
<img src="https://github.com/user-attachments/assets/6590591b-4540-4411-bec4-08803b489419" />
<img src="https://github.com/user-attachments/assets/f4ae4fdc-eebd-4560-923a-bb9c4c52e4e3" />
<img src="https://github.com/user-attachments/assets/a989674e-8c32-4e88-ae90-f2c7b81c455b" />
<img src="https://github.com/user-attachments/assets/33f295c4-df99-41c2-8a43-375768cddcb5" />
<img src="https://github.com/user-attachments/assets/a8a8c4f2-4d46-4323-9b57-64a269409797" />

#### Resident Management (`/manager/residents`)

**Purpose**: Comprehensive management of elderly resident profiles, preferences, and engagement tracking

**Step-by-step Maintenance Instructions**:

1. **Adding New Residents**:
   - Click "Add Resident" button
   - Fill in required information:
     - **Full Name**: Enter resident's full name (supports Hebrew and English)
     - **Birth Date**: Select birth date
     - **Gender**: Select Male or Female
   - Add optional information:
     - **Phone Number**: Contact number (validates Israeli phone formats)
     - **Date of Aliyah**: Immigration date to Israel
     - **Country of Aliyah**: Country of origin
     - **Education**: Educational background
     - **Cooperation Level**: Rate from 1-3 for matching purposes
   - **Languages**: Select from 50+ languages (Hebrew, Arabic, English, etc.)
   - **Hobbies**: Choose from 45+ hobbies (Reading, Music, Gardening, etc.)
   - **Needs**: Select from 20+ needs (Companionship, Medical Assistance, etc.)
   - **Availability**: Set weekly schedule preferences (Morning/Afternoon/Evening)
   - **Notes**: Add special considerations or medical information
   - Click "Create Resident" to save

2. **Managing Existing Residents**:
   - **Search**: Use search bar to find residents by name
   - **Sort**: Sort by name, age, join date, total hours, or sessions
   - **Filter**: Filter by status (All, Active, Inactive) or use advanced filters
   - **View Modes**: Switch between List and Grid views
   - **Edit**: Click edit icon to modify any resident information

3. **Advanced Filtering**:
   - Click "More Filters" for detailed filtering options:
     - Age range filtering
     - Total hours range
     - Total sessions range
     - Join date range
   - Apply multiple filters simultaneously
   - Reset filters to clear all selections

4. **Bulk Operations**:
   - Select multiple residents using checkboxes
   - Perform bulk actions:
     - **Activate**: Enable multiple residents at once
     - **Deactivate**: Disable multiple residents
     - **Delete**: Remove multiple residents (only if no sessions recorded)
   - Export selected residents to CSV

5. **Data Import/Export**:
   - **Export**: Download resident data as CSV file
   - **Import**: Upload CSV file with new residents
   - **Sample File**: Download template CSV for proper import format
   - **Validation**: System validates data format and required fields
   - **Bilingual Support**: Handles Hebrew and English data seamlessly

6. **Resident Status Management**:
   - **Active**: Residents available for volunteer matching
   - **Inactive**: Residents temporarily unavailable (won't appear in matching)
   - **Delete**: Remove residents (only allowed if no sessions recorded)

**Screenshots**:
<img src="https://github.com/user-attachments/assets/52b92e13-9a22-4948-a520-8127b56feabd" />
<img src="https://github.com/user-attachments/assets/6fc42dcd-f883-4387-bb3d-78d1283e617f" />
<img src="https://github.com/user-attachments/assets/4e573dbd-c3c2-45ea-b5bd-71fa87d18361" />
<img src="https://github.com/user-attachments/assets/51d66616-fb66-474a-94f1-542697ba5259" />
<img src="https://github.com/user-attachments/assets/a03697d3-8b5b-4e8a-8089-f31f58375b38" />

#### Matching Rules Configuration (`/manager/matching-rules`)

**Purpose**: Advanced AI-powered volunteer-resident matching algorithm configuration with comprehensive testing and preview capabilities

**Step-by-step Maintenance Instructions**:

1. **Understanding the Matching System**:
   - **Essential Rules**: Core matching factors that determine volunteer-resident compatibility
   - **Advanced Rules**: Fine-tuning options for specialized matching scenarios
   - **Real-time Testing**: Live testing against actual volunteer and resident data
   - **Preview Mode**: See how specific volunteers/residents would match before implementation

2. **Core Matching Factors Configuration**:
   - **Skills Match** (0-10): Weight for matching volunteer skills with resident needs
   - **Hobbies Match** (0-10): Weight for shared interests and activities
   - **Language Match** (0-10): Weight for language compatibility and communication
   - **Availability Match** (0-10): Weight for time slot compatibility
   - **Require Exact Availability** (Toggle): Whether volunteers must match exact time requirements
   - **Gender Match** (Toggle): Whether to consider gender preferences in matching
   - **Age Proximity** (0-10): Weight for age similarity between volunteers and residents
   - **Prioritize Least Visits** (0-10): Priority for residents with fewer recent visits

3. **Testing and Validation**:
   - **Test Rules**: Comprehensive testing against all volunteer-resident combinations
   - **Detailed Scoring**: View individual factor scores, weights, and reasoning
   - **Sortable Results**: Sort by match score (ascending/descending)
   - **Factor Analysis**: Expandable details showing why each match scored as it did
   - **Real-time Feedback**: Immediate results with detailed explanations

4. **Preview Mode**:
   - **By Volunteer**: See how a specific volunteer matches with all residents
   - **By Resident**: See how a specific resident matches with all volunteers
   - **Individual Analysis**: Detailed breakdown of match factors for selected pairs
   - **Score Visualization**: Color-coded scores (Green: 80+, Amber: 60-79, Red: <60)

5. **Configuration Management**:
   - **Save Changes**: Persist configuration changes to database
   - **Dismiss Changes**: Revert unsaved modifications
   - **Reset to Default**: Restore original system settings

**Screenshots**:
<img src="https://github.com/user-attachments/assets/b7cd1922-e102-40b0-bdd1-f1bd544e63cb" />
<img src="https://github.com/user-attachments/assets/4d34f820-5ad0-4c37-a1af-0c3caca6a544" />
<img src="https://github.com/user-attachments/assets/f15939aa-3936-4343-8776-2127bdb06d90" />
<img src="https://github.com/user-attachments/assets/5c3c28b6-18c9-445d-b8d7-d39f9c723e07" />

#### Reports Generation (`/manager/reports`)

**Purpose**: Comprehensive reporting system for generating, managing, and exporting activity reports with bilingual PDF support

**Step-by-step Maintenance Instructions**:

1. **Report Categories and Navigation**:
   - **All Reports**: View all generated reports across all categories
   - **Volunteer Reports**: Reports focused on volunteer activities and engagement
   - **Resident Reports**: Reports on resident participation and sessions
   - **External Group Reports**: Reports for external group visits and activities

2. **Generating New Reports**:
   - Click "Generate Report" button
   - **Participant Type**: Select Volunteer, Resident, or External Group
   - **Report Scope**: Choose between:
     - **All**: Generate report for all participants of selected type
     - **Individual**: Generate report for specific participant
   - **Participant Selection**: If individual scope, select specific volunteer/resident/group
   - **Time Range**: Set start and end dates for the report period
   - Click "Generate Report" to create the report  

3. **Report Types Available**:
   - **Individual Volunteer Report**: Detailed activity report for specific volunteer
   - **All Volunteers Report**: Summary report for all volunteers
   - **Individual Resident Report**: Activity report for specific resident
   - **All Residents Report**: Summary report for all residents
   - **Individual External Group Report**: Visit report for specific external group
   - **All External Groups Report**: Summary report for all external groups

4. **Report Content and Data**:
   - **Summary Statistics**: Total participants, sessions, hours, attendance records
   - **Individual Details**: Per-participant breakdown with activity history
   - **Session Information**: Date, time, duration, status for each session
   - **Attendance Records**: Present, absent, late, missing status tracking
   - **Engagement Metrics**: Hours volunteered, sessions attended, participation rates

5. **Export and Printing**:
   - **Download PDF**: Export reports as professionally formatted PDF files
   - **Print Reports**: Send reports directly to printer
   - **Bilingual Support**: PDFs support both Hebrew (RTL) and English (LTR)
   - **Professional Formatting**: Includes headers, footers, page numbers, and generation dates

6. **Report Status Tracking**:
   - **Ready to Export**: Reports generated but not yet downloaded
   - **Exported**: Reports that have been downloaded or printed
   - **Status Indicators**: Visual indicators for report export status

**Screenshots**:
<img src="https://github.com/user-attachments/assets/2af2407b-76aa-41a6-b313-14faf9759031" />
<img src="https://github.com/user-attachments/assets/6af23828-bf75-4abc-b181-aa5c5922e3de" />

#### Settings Management (`/manager/settings`)

**Purpose**: Manage system preferences and user account settings

**Step-by-step Maintenance Instructions**:

1. **Password Management**:
   - Change your login password
   - Ensure password meets security requirements (8+ characters, uppercase, lowercase, number, special character)
   - Click "Change Password" to update

2. **Language Settings**:
   - Switch between Hebrew and English
   - Click "Change Language" to save preference
   - Changes apply immediately to the interface

**Screenshot**:
<img src="https://github.com/user-attachments/assets/901d000a-1e98-44b6-b3fa-5d605e2c0309" />

### Permission Management

**Role-Based Access Control**:

1. **Manager Permissions** (Full Access):
   - All volunteer and resident management functions
   - Session scheduling and approval
   - Report generation and system configuration
   - Matching rules configuration
   - User account management

2. **Volunteer Permissions** (Limited Access):
   - View personal dashboard and statistics
   - Browse available sessions
   - Request session participation
   - Mark personal attendance
   - Update personal profile information

**Managing User Roles**:
- User roles are set during account creation
- Only managers can create new user accounts
- Role changes require manager intervention
- Inactive users cannot access the system

### Volunteer Role Guide

#### Dashboard (`/volunteer`)

**Purpose**: Personal overview of volunteer activities

**Key Features**:
- View upcoming sessions
- See personal statistics (total hours, sessions attended)
- Quick access to calendar and appointments

#### Calendar (`/volunteer/calendar`)

**Purpose**: Browse and request session participation

**Step-by-step Instructions**:
1. View available sessions by date
2. Click on any session to see details
3. Click "Request Participation" to apply
4. Wait for manager approval
5. View session status (Pending, Approved, Rejected)

#### Appointments (`/volunteer/appointments`)

**Purpose**: Manage session requests and view history

**Step-by-step Instructions**:
1. View all session requests (pending, approved, rejected)
2. Cancel pending requests if needed
3. View past session history
4. Check session details and resident information

#### Attendance (`/volunteer/attendance`)

**Purpose**: Mark attendance for completed sessions

**Step-by-step Instructions**:
1. View completed sessions that require attendance marking
2. Click "Mark Attendance" for each session
3. Confirm attendance status (Present, Absent, Late)
4. Add any notes about the session

#### Profile (`/volunteer/profile`)

**Purpose**: Manage personal information and preferences

**Step-by-step Instructions**:
1. Update personal information (name, phone, birth date)
2. Modify skills, hobbies, and languages
3. Update availability schedule
4. Change password (required on first login)
5. View volunteer statistics and history

## 5. FAQ and Troubleshooting

### Common Issues and Solutions

**Q: I can't see the Hebrew/English interface**
A:
- Go to Settings page
- Select preferred language
- Click "Change Language"
- Refresh the page if needed

**Q: Matching algorithm is not working as expected**
A:
- Review matching rules configuration
- Check if volunteer and resident data is complete
- Test rules using the "Test Rules" feature
- Adjust rule weights based on test results

**Q: How do I backup volunteer and resident data?**
A:
- Use the export function in Volunteer/Resident management
- Download CSV files regularly
- Store backups securely
- Consider automated backup solutions

**Q: What happens if I accidentally delete a volunteer/resident?**
A:
- Check if data can be restored from backups
- Recreate account if necessary
- Update any related session assignments

## 6. Support

### Contact Information

**For Technical Support**:
- **Development Team**: Software Engineering students at Azrieli College of Engineering Jerusalem
- **Course**: Software Engineering in the Service of the Community
- **Email**: jabersa@post.jce.ac.il
- **Phone**: 0543345334

### Maintenance Schedule

**Regular Maintenance Tasks**:
- **Daily**: Review pending volunteer requests and session approvals
- **Weekly**: Generate activity reports and review volunteer engagement
- **Monthly**: Update matching rules based on performance data
- **Quarterly**: Review and update volunteer and resident information

---

**Document Version**: 1.0\
**Last Updated**: 13/07/2025\
**Prepared By**: Development Team\
**Approved By**: Neveh Horim Administration