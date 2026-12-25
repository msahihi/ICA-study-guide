# Mock Exam Questions

Practice exams to assess your exam readiness. The real Istio Certified Associate (ICA) exam is a 2-hour, performance-based exam with 15-20 tasks (these mocks have 16): you complete hands-on tasks on a live cluster instead of answering multiple-choice questions. These mock exams follow the same style.

## Available Mock Exams

- [Mock Exam Set 1](mock-exam-set-1.md) - 16 hands-on tasks, 120 minutes, moderate difficulty
- [Mock Exam Set 2](mock-exam-set-2.md) - 16 hands-on tasks, 120 minutes, harder multi-step tasks

**Exam Tool Versions**: Istio v1.31.x, Kubernetes v1.36 (kind). See [labs/README.md](../labs/README.md) for the cluster setup.

## How to Use Mock Exams

1. **Simulate Exam Conditions**: Set a 2-hour timer, work without interruptions, and use only [`istio.io`](https://istio.io/latest/docs/) and [`kubernetes.io`](https://kubernetes.io/docs/) as references
2. **Don't Peek**: Attempt every task before opening its solution
3. **Verify Yourself**: Each task has a verification step; run it, since the real exam grades the cluster state
4. **Review Thoroughly**: Read the solution even for tasks you completed, and compare speed and approach
5. **Track Progress**: Note your score and which domains cost you the most time
6. **Study Gaps**: Review the matching domain topics and labs, then redo the failed tasks
7. **Reset Between Attempts**: Recreate the cluster so leftovers don't affect the next run

## Scoring

Each task has a point value, and the values add up to 100. The official passing score is 68%, so treat 68% as the minimum and aim higher.

- **85-100%**: Ready for the exam
- **68-84%**: Passing, but a bad day could fail you. Review weak areas
- **55-67%**: Not yet. More study needed
- **Below 55%**: Review all domains thoroughly

## Tips

- Read each task completely before typing; note the namespace and resource names it requires
- Skip a task that stalls you after about 10 minutes and come back to it
- Use `kubectl ... --dry-run=client -o yaml` and `istioctl` shortcuts instead of writing YAML from scratch
- Copy YAML examples from the Istio documentation and adapt them
- Always verify the result with a command, such as `istioctl analyze` or a `curl` from a test pod
- Review the [cheatsheet](../ICA_CHEATSHEET.md) the day before the exam
