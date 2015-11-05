This branch implements mocks for SWF endpoints, mapping directly to `boto.swf.Layer1`, which is the low-level layer used by `boto.swf.Layer2` and libraries above.

Implemented endpoints ([by category](http://docs.aws.amazon.com/amazonswf/latest/developerguide/swf-api-by-category.html)):
- **Actions Related to Activities**
  - [x] PollForActivityTask
  - [x] RespondActivityTaskCompleted
  - [x] RespondActivityTaskFailed
  - [ ] RespondActivityTaskCanceled
  - [x] RecordActivityTaskHeartbeat
- **Actions Related to Deciders**
  - [x] PollForDecisionTask
  - [x] RespondDecisionTaskCompleted (partial; see below)
- **Actions Related to Workflow Executions**
  - [ ] RequestCancelWorkflowExecution
  - [x] StartWorkflowExecution
  - [ ] SignalWorkflowExecution
  - [x] TerminateWorkflowExecution
- **Actions Related to Administration**
  - *Activity Management*
    - [x] RegisterActivityType
    - [x] DeprecateActivityType
  - *Workflow Management*
    - [x] RegisterWorkflowType
    - [x] DeprecateWorkflowType
  - *Domain Management*
    - [x] RegisterDomain
    - [x] DeprecateDomain
- **Visibility Actions**
  - *Activity Visibility*
    - [x] ListActivityTypes
    - [x] DescribeActivityType
  - *Workflow Visibility*
    - [x] ListWorkflowTypes
    - [x] DescribeWorkflowType
  - *Workflow Execution Visibility*
    - [x] DescribeWorkflowExecution
    - [ ] ListOpenWorkflowExecutions
    - [ ] ListClosedWorkflowExecutions
    - [ ] CountOpenWorkflowExecutions
    - [ ] CountClosedWorkflowExecutions
    - [x] GetWorkflowExecutionHistory
  - *Domain Visibility*
    - [x] ListDomains
    - [x] DescribeDomain
  - *Task List Visibility*
    - [x] CountPendingActivityTasks
    - [x] CountPendingDecisionTasks

Implemented decision types for [RespondDecisionTaskCompleted endpoint](http://docs.aws.amazon.com/amazonswf/latest/apireference/API_RespondDecisionTaskCompleted.html):
- [ ] CancelTimer
- [ ] CancelWorkflowExecution
- [ ] ContinueAsNewWorkflowExecution
- [x] CompleteWorkflowExecution
- [x] FailWorkflowExecution
- [ ] RecordMarker
- [ ] RequestCancelActivityTask
- [ ] RequestCancelExternalWorkflowExecution
- [x] ScheduleActivityTask
- [ ] ScheduleLambdaFunction
- [ ] SignalExternalWorkflowExecution
- [ ] StartChildWorkflowExecution
- [ ] StartTimer

Implemented [timeout types](http://docs.aws.amazon.com/amazonswf/latest/developerguide/swf-timeout-types.html):
- [x] Workflow Execution: Execution Start to Close
- [x] Decision Task: Start to Close
- [x] Activity Task: Heartbeat
- [ ] Activity Task: Schedule to Close
- [ ] Activity Task: Schedule to Start
- [ ] Activity Task: Start to Close

Limitations:
- permissions and request limits are not implemented, namely `LimitExceededFault` and `OperationNotPermittedFault` ; I don't think it's needed for now
- pagination and max number of results are generally not implemented (`nextPageToken` is omitted in responses ; `nextPageToken` and `maximumPageSize` have no effect in requests) ; any pointer to help implement that in an elegant way? maybe useless?
- in case of timeouts, the timeout events are properly timestamped but the successive decisions may not be ; this is because we don't have a running daemon to handle things at regular interval, so history is computed on demand afterwards ; this will eventually be fixed