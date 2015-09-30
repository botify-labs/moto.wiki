This branch implements mocks for SWF endpoints, mapping directly to `boto.swf.Layer1`.

Implemented endpoints ([by category](http://docs.aws.amazon.com/amazonswf/latest/developerguide/swf-api-by-category.html)):
- **Actions Related to Activities**
  - [ ] PollForActivityTask
  - [ ] RespondActivityTaskCompleted
  - [ ] RespondActivityTaskFailed
  - [ ] RespondActivityTaskCanceled
  - [ ] RecordActivityTaskHeartbeat
- **Actions Related to Deciders**
  - [ ] PollForDecisionTask
  - [ ] RespondDecisionTaskCompleted
- **Actions Related to Workflow Executions**
  - [ ] RequestCancelWorkflowExecution
  - [ ] StartWorkflowExecution
  - [ ] SignalWorkflowExecution
  - [ ] TerminateWorkflowExecution
- **Actions Related to Administration**
  - *Activity Management*
    - [ ] RegisterActivityType
    - [ ] DeprecateActivityType
  - *Workflow Management*
    - [ ] RegisterWorkflowType
    - [ ] DeprecateWorkflowType
  - *Domain Management*
    - [x] RegisterDomain
    - [x] DeprecateDomain
  - *Workflow Execution Management*
    - [ ] RequestCancelWorkflowExecution
    - [ ] TerminateWorkflowExecution
- **Visibility Actions**
  - *Activity Visibility*
    - [ ] ListActivityTypes
    - [ ] DescribeActivityType
  - *Workflow Visibility*
    - [ ] ListWorkflowTypes
    - [ ] DescribeWorkflowType
  - *Workflow Execution Visibility*
    - [ ] DescribeWorkflowExecution
    - [ ] ListOpenWorkflowExecutions
    - [ ] ListClosedWorkflowExecutions
    - [ ] CountOpenWorkflowExecutions
    - [ ] CountClosedWorkflowExecutions
    - [ ] GetWorkflowExecutionHistory
  - *Domain Visibility*
    - [x] ListDomains
    - [x] DescribeDomain
  - *Task List Visibility*
    - [ ] CountPendingActivityTasks
    - [ ] CountPendingDecisionTasks

Limitations:
- permissions and request limits are not implemented (is it needed? if so I'd love
	to see an example of that elsewhere)
- ...