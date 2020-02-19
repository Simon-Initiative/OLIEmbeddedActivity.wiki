# Overview

Logging is an important part of any LMS that has an analytics back-end. In the case of OLI logging drives two databases. First of all data is stored as transactions for further analysis in tools like [DataShop](https://pslcdatashop.web.cmu.edu/). More directly, OLI activities log to the Dashboard, allowing instructors to obtain a view on how students are performing.

![CTAT Folder Layout](https://raw.githubusercontent.com/wiki/CMUOLI/OLI/images/oli-logging-flow.png)

## Session
A session is a collection of actions. A session begins when a user signs in to OLI and continues until the user signs out, closes their web browser, or idle for longer than two hours. Each session has a unique identifier and is associated with an individual user. All actions are associated with a session. Sessions are not represented directly in the raw output. Instead, each action is annotated with a session ID.

## Action
An action can be any meaningful action initiated by either the system or the user. Actions consist of the following fields. Note, the fields are labeled different between export formats. The list below corresponds to the XML export.

* **session_id** Session identifier, the session to which this action belongs
* **user_guid** User identifier, the user who is the subject or object of this action
* **source_id** The source of the action. The system or software component where the action
occurred. For example, a source of ASSESSMENT_ACTIVITY indicates the user was interacting with an assessment exercise.
* **date_time** Timetamp of the action.
* **timezone** Time zone of the timestamp.
* **action_id** The action performed. For example, LOGIN indicates the user signed in to the OLI
system. EVALUATE_QUESTION indicates the system evaluated the student’s responses to a question.
* **info_type** The type of data contained in the info field below. The info_type and info fields form a
name / value pair. They contain the payload data for the action.
info The value of the action. Information resulting from or describing the action performed.

## Supplement

If you want to log any supplemental data then fill in this object, it works together and is attached to the ActionLog object described above. A supplement contains additional information supplementing or further describing an action. An action may have zero or more supplements. Each supplement pertains to a single action. Supplements are commonly used to structure additional fields or name/value pairs.
* **action_id** Session identifier, the session to which this action belongs
* **source_id** The source of the action. The system or software component where the action
occurred. For example, a source of ASSESSMENT_ACTIVITY indicates the user was interacting with an assessment exercise.
* **action_id** The action performed. For example, LOGIN indicates the user signed in to the OLI
system. EVALUATE_QUESTION indicates the system evaluated the student’s responses to a question.
* **info_type** The type of data contained in the info field below. The info_type and info fields form a
name / value pair. They contain the payload data for the action.

## Common Log Action Names

* START_ATTEMPT
* START_STEP
* START_STEP_TRACK
* EVALUATE_QUESTION
* EVALUATE_RESPONSE
* EVALUATE_RESPONSE_TRACK
* VIEW_HINT
* VIEW_HINT_TRACK
* VIEW_REPORT
* SET_SECTION_OPTIONS
* VIEW_PREFACE
* VIEW_PAGE
* SAVE_ATTEMPT
* SUBMIT_ATTEMPT
* SCORE_QUESTION
* MARK_CORRECT
* SET_AUTOMATIC_OUTCOME
* SET_ACTIVITY_OPTIONS
* CLEAR_ACTIVITY_OPTIONS
* SET_HINT_VISIBILITY
* INSTRUCTOR_SCORE
* OVERRIDE_SCORE
* RESET_ATTEMPT

## Sources
* **AUTHENTICATION_SERVICE** The authentication service. Tracks sign in and sign out events.
* **COURSE_SERVICE** The course management services. Tracks course registration events.
* **WEBUI** The web based user interface. Tracks navigation through the system.
* **WORKBOOK_SERVICE** The learning page service. Tracks when students access a page of the course.
* **ASSESSMENT_ACTIVITY** The assessment services. Tracks the delivery student interactions with assessment questions. This includes practice questions which appear within the course content and the summative checkpoint activities.

## Examples
Examples

```xml
<?xml version="1.0"?>
<log_session session_id="b828c51b80020c2b003f8504b73281e3" user_guid="teststudent1">
    <log_action source_id="AUTHENTICATION_SERVICE" date_time="2011/06/22 12:22:17" timezone="America/New_York" action_id="LOGIN" info_type="sessionId">
    <![CDATA[b828c51b80020c2b003f8504b73281e3]]>
</log_action>
</log_session>
```

The user teststudent1 signed into the OLI system on June 22, 2011 at 12:22pm EDT. The user’s session ID was b828c51b80020c2b003f8504b73281e3.

```xml
<?xml version="1.0"?>
<log_session session_id="b828c51b80020c2b003f8504b73281e3" user_guid="teststudent1">
    <log_action source_id="COURSE_SERVICE" date_time="2011/06/22 12:22:22" timezone="America/New_York" action_id="REGISTER" info_type="sectionGuid">
    <log_supplement source_id="COURSE_SERVICE" action_id="SET_REGISTRATION_ROLE" info_type="role">
        <![CDATA[student]]>
    </log_supplement>
    <log_supplement source_id="COURSE_SERVICE" action_id="SET_REGISTRATION_STATUS" info_type="status">
        <![CDATA[approval]]>
    </log_supplement>
    <![CDATA[b827d18480020c2b01227b59ccbaa73c]]>
</log_action>
</log_session>
```

The user teststudent1 registered for the course b827d18480020c2b01227b59ccbaa73c as a student on June 22, 2011 at 12:22pm EDT. The student is awaiting approval to participate in the course.

```xml
<?xml version="1.0"?>
<log_session session_id="b829b0f380020c2b01cd957d81b68ddb" user_guid="teststudent1">
  <log_action source_id="ASSESSMENT_ACTIVITY" date_time="2011/06/22 12:23:39" timezone="America/ New_York" action_id="EVALUATE_QUESTION" info_type="externalId">
    <log_supplement source_id="ASSESSMENT_ACTIVITY" action_id="EVALUATE_QUESTION" info_type="attempt"><![CDATA[1]]></log_supplement>
    <log_supplement source_id="ASSESSMENT_ACTIVITY" action_id="EVALUATE_QUESTION" info_type="question"><![CDATA[lbd_dataset_q2a]]></log_supplement>
  </log_action>
</log_session>
```

At 12:23pm EDT on June 22, 2011 the user teststudent1 responded to the question lbd_dataset_q2a in the exercise _m2_dataset_lbd_inline. The student responded “C” which was marked correct. The student received the feedback “Good job! Zipcodes categorize individuals by geographic location.” By naming convention, the exercise is located in module 2 and is a learn by doing activity type.

# Logging to the Dashboard



# Logging to DataShop

[Tutor Logging](https://github.com/CMUCTAT/CTAT/wiki/Logging)
