# Questions for InfluxData

This is an introductory call. We run a managed InfluxDB Cloud 1 deployment for continuous sensor telemetry, dashboards, and historical recalculations, and we are deciding whether to move to InfluxDB 3. We have not chosen a specific InfluxDB 3 product yet.

## 1. Should we migrate, and to what?

1. **Is a move worth it for our workload, and which InfluxDB 3 product would you recommend?** Given our Cloud 1 deployment and workload, which offering fits best: InfluxDB 3 Cloud, Cloud Dedicated, Serverless, or another option? Where would you expect a measurable improvement, and where would you expect similar performance?
2. **What is the support outlook for our Cloud 1 cluster?** Are any changes to support, the SLA, or service availability planned that should affect our timeline?
3. **What would the equivalent setup cost?** Could you estimate the monthly cost of the recommended product for a workload like ours, based on our Cloud 1 usage?
4. **Can we run InfluxDB 3 on-premises without internet access?** Some customers may need our solution deployed on their own servers with no internet connection. Today we can do this with the InfluxDB v1 Docker image. As we understand it, InfluxDB 3 Core is free but is aimed at recent data, so long history would need InfluxDB 3 Enterprise. Is that right? If so, can a commercial Enterprise license be activated fully offline, for example with a license file, given that trial and at-home licenses are activated by email?

## 2. Migration blockers

We did a quick review of our backend against your documentation. If we decide to migrate, we would first run our QA environment against InfluxDB 3. Before that, we want to understand the following points, because they decide how much of our backend we would need to rewrite.

1. **Historical data.** Can your team migrate our full history from managed Cloud 1, or would we need to do it ourselves? How difficult is this process in practice?

The next three points are the main risks we found. We could not fully understand them from the documentation, so we would like to confirm them with you.

2. **`SELECT … INTO`.** Our backend mostly uses InfluxDB v1 writes and read-only InfluxQL queries through `node-influx`, which looks compatible. However, some jobs use `SELECT … INTO` to write calculated results back, for example a moving average, and InfluxDB 3 does not support it. Is the processing engine available in the recommended product, and would you use it for this, or should we calculate in our application and write the results?
3. **Deleting data.** Our backend deletes points by tag (device ID) and time range, then immediately writes recalculated values into the same range. It also drops all series of a replaced device. We see that InfluxDB 3 Enterprise supports asynchronous row deletion by time range and tag. Is the same available in the recommended product? Would a pending delete also remove rows written after the delete request? Is there a practical limit if we need to delete data for many devices?
4. **Replacing recalculated values.** Your documentation says that overwriting a point with the same table, tag set, and timestamp is not deterministic, and recommends append-only patterns. Given that, and that deletes are asynchronous, what pattern do you recommend for replacing recalculated values for a time range?
