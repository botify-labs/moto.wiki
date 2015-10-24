This branch implements mocks for SWF endpoints, mapping directly to `boto.swf.Layer1`, which is the low-level layer used by `boto.swf.Layer2` and libraries above.

Implemented endpoints ([by category](http://docs.aws.amazon.com/amazonswf/latest/developerguide/swf-api-by-category.html)):
- **Actions Related to Activities**
  - [ ] PollForActivityTask
  - [ ] RespondActivityTaskCompleted
  - [ ] RespondActivityTaskFailed
  - [ ] RespondActivityTaskCanceled
  - [ ] RecordActivityTaskHeartbeat
- **Actions Related to Deciders**
  - [x] PollForDecisionTask
  - [ ] RespondDecisionTaskCompleted (partial; see below for which decisions are implemented)
- **Actions Related to Workflow Executions**
  - [ ] RequestCancelWorkflowExecution
  - [x] StartWorkflowExecution
  - [ ] SignalWorkflowExecution
  - [ ] TerminateWorkflowExecution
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
    - [ ] CountPendingActivityTasks
    - [x] CountPendingDecisionTasks

Implemented decision types for RespondDecisionTaskCompleted endpoint:
- [ ] CancelTimer
- [ ] CancelWorkflowExecution
- [ ] ContinueAsNewWorkflowExecution
- [x] CompleteWorkflowExecution
- [x] FailWorkflowExecution
- [ ] RecordMarker
- [ ] RequestCancelActivityTask
- [ ] RequestCancelExternalWorkflowExecution
- [ ] ScheduleActivityTask
- [ ] ScheduleLambdaFunction
- [ ] SignalExternalWorkflowExecution
- [ ] StartChildWorkflowExecution
- [ ] StartTimer

Limitations:
- permissions and request limits are not implemented, namely `LimitExceededFault` and `OperationNotPermittedFault` ; I don't think it's needed for now
- pagination and max number of results are generally not implemented (`nextPageToken` is omitted in responses ; `nextPageToken` and `maximumPageSize` have no effect in requests) ; any pointer to help implement that in an elegant way? maybe useless?
- TODO: implement timeouts