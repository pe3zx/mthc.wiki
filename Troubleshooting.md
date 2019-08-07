## MISP: exec user process caused "no such file or directory"

This would be happened due to format of `run.sh` on [pe3zx/misp-docker](https://github.com/pe3zx/misp-docker/blob/master/web/run.sh) is incorrect. Make sure EOL of `run.sh` file is Unix-style. You can change EOL on the file with `dos2unix` like this:

```
dos2unix run.sh
```

## TheHive: Missing MISP connectors

In hardened environment, permissions of files are being configured which may resulting as missing of modules or connectors. For example in my environment, `connectors.misp.MispConnect` isn't loaded when TheHive is spinning up and no errors is provided.

```
thehive_1        | [info] o.r.Reflections - Reflections took 200 ms to scan 5 urls, producing 123 keys and 1346 values 
thehive_1        | [info] module - Loading model class models.AlertModel
thehive_1        | [info] module - Loading model class models.CaseModel
thehive_1        | [info] module - Loading model class connectors.cortex.models.JobModel
thehive_1        | [info] module - Loading model class connectors.cortex.models.ReportTemplateModel
thehive_1        | [info] module - Loading model class models.UserModel
thehive_1        | [info] module - Loading model class models.ArtifactModel
thehive_1        | [info] module - Loading model class org.elastic4play.services.AttachmentModel
thehive_1        | [info] module - Loading model class connectors.cortex.models.ActionModel
thehive_1        | [info] module - Loading model class models.TaskModel
thehive_1        | [info] module - Loading model class models.DashboardModel
thehive_1        | [info] module - Loading model class org.elastic4play.services.DBListModel
thehive_1        | [info] module - Loading model class models.CaseTemplateModel
thehive_1        | [info] module - Loading model class models.AuditModel
thehive_1        | [info] module - Loading model class models.LogModel
thehive_1        | [info] a.e.s.Slf4jLogger - Slf4jLogger started
thehive_1        | [info] a.r.Remoting - Starting remoting
thehive_1        | [info] a.r.Remoting - Remoting started; listening on addresses :[akka.tcp://application@172.16.0.12:2552]
thehive_1        | [info] a.r.Remoting - Remoting now listens on addresses: [akka.tcp://application@172.16.0.12:2552]
thehive_1        | [info] a.c.Cluster(akka://application) - Cluster Node [akka.tcp://application@172.16.0.12:2552] - Starting up, Akka version [2.5.19] ...
thehive_1        | [info] a.c.Cluster(akka://application) - Cluster Node [akka.tcp://application@172.16.0.12:2552] - Registered cluster JMX MBean [akka:type=Cluster]
thehive_1        | [info] a.c.Cluster(akka://application) - Cluster Node [akka.tcp://application@172.16.0.12:2552] - Started up successfully
thehive_1        | [info] a.c.Cluster(akka://application) - Cluster Node [akka.tcp://application@172.16.0.12:2552] - No seed-nodes configured, manual cluster join required
thehive_1        | [info] o.e.p.PluginsService - no modules loaded
thehive_1        | [info] o.e.p.PluginsService - loaded plugin [org.elasticsearch.index.reindex.ReindexPlugin]
thehive_1        | [info] o.e.p.PluginsService - loaded plugin [org.elasticsearch.join.ParentJoinPlugin]
thehive_1        | [info] o.e.p.PluginsService - loaded plugin [org.elasticsearch.percolator.PercolatorPlugin]
thehive_1        | [info] o.e.p.PluginsService - loaded plugin [org.elasticsearch.script.mustache.MustachePlugin]
thehive_1        | [info] o.e.p.PluginsService - loaded plugin [org.elasticsearch.transport.Netty3Plugin]
thehive_1        | [info] o.e.p.PluginsService - loaded plugin [org.elasticsearch.transport.Netty4Plugin]
```

In this situation, verify that the permission of `/etc/thehive/application.conf` and make sure that the file is configured to be read by anyone.

```
chmod +r application.conf
```