# Group Policy Scheduled Tasks Lab

![Status](https://img.shields.io/badge/Project-Completed-success)
![Group Policy](https://img.shields.io/badge/Management-Group%20Policy-0078D4)
![Automation](https://img.shields.io/badge/Focus-Scheduled%20Tasks-2F6FED)

A completed Windows domain lab in which I deployed and validated scheduled tasks centrally through Group Policy Preferences.

> **Status:** Completed and validated. This repository documents work already performed in a private lab. Real task names, scripts, paths, users, computer names and domain values have been generalized.

## Objectives completed

- Created a centrally managed scheduled task through Group Policy
- Selected the correct user or system security context
- Configured triggers, actions and conditions
- Targeted the task to selected domain computers
- Refreshed policy and validated task creation
- Ran the task manually and through its trigger
- Reviewed task history and operational logs
- Tested update, replace and delete behavior
- Documented findings

## Implementation summary

1. Prepared a controlled script or command for task execution.
2. Created a Group Policy Object for scheduled-task deployment.
3. Added a Scheduled Task preference item under Computer Configuration.
4. Configured the action, trigger, security context and run conditions.
5. Linked the GPO to the target computer OU.
6. Refreshed Group Policy on a domain endpoint.
7. Confirmed that the task appeared in Task Scheduler.
8. Ran the task and verified its expected output.
9. Reviewed task history, result codes and Group Policy logs.
10. Tested how preference actions affected later changes and removal.

## Validation commands

```powershell
gpupdate /force
gpresult /h "$env:USERPROFILE\Desktop\ScheduledTask-GPResult.html"
Get-ScheduledTask -TaskName "<task-name>"
Get-ScheduledTaskInfo -TaskName "<task-name>"
Start-ScheduledTask -TaskName "<task-name>"
Get-WinEvent -LogName "Microsoft-Windows-TaskScheduler/Operational" -MaxEvents 30
```

```cmd
schtasks /query /tn "<task-name>" /v /fo list
```

## Outcome

The scheduled task was created on the targeted domain endpoint and executed successfully under the intended security context. Computers outside the linked OU did not receive the task, confirming correct scope control.

## Findings

- A task could exist but still fail because its security context lacked access to the script, network path or protected resource.
- Running as `SYSTEM` provided local machine rights but did not automatically provide access to remote shares as a normal user.
- The Group Policy Preference action mattered: Create, Update, Replace and Delete produced different behavior during later policy changes.
- Task history and the Task Scheduler operational log gave clearer failure details than the Last Run Result alone.
- UNC paths were more reliable than mapped drive letters because background tasks did not always have the same user drive mappings.
- Testing both automatic triggers and manual execution helped separate trigger problems from action or permission problems.

## Skills demonstrated

- Group Policy Preferences
- Scheduled Task deployment
- Windows security contexts
- Trigger and action configuration
- OU-based targeting
- Task Scheduler troubleshooting
- Event-log validation
- Technical documentation

## Security notes

- No credentials or sensitive scripts are stored in this repository.
- All task names, paths and domain identifiers are generalized.
- The lab was completed in a controlled non-production environment.

## Author

**Dewald Pretorius** — L2 IT Support Engineer
