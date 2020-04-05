# Elasticsearch + Logstash + kibana (ELK) + beats for Security Information and Event Management (SIEM)
[Elasticsearch](https://www.elastic.co/elasticsearch) is a distributed, RESTful search and analytics engine capable of addressing a growing number of use cases. As the heart of the free and open Elastic Stack, it centrally stores your data for lightning fast search, fine-tuned relevancy, and powerful analytics that scale with ease.

[Logstash](https://www.elastic.co/logstash) is an open source, server-side data processing pipeline that ingests data from a multitude of sources simultaneously, transforms it, and then sends it to your favorite "stash."

[Kibana](https://www.elastic.co/kibana) lets you visualize your Elasticsearch data and navigate the Elastic Stack so you can do anything from tracking query load to understanding the way requests flow through your apps.

[Beats](https://www.elastic.co/beats) is the platform for single-purpose data shippers. They send data from hundreds or thousands of machines and systems to Logstash or Elasticsearch.  There are several useful flavors.
* [Filebeat](https://www.elastic.co/beats/filebeat) helps you keep the simple things simple by offering a lightweight way to forward and centralize logs and files.
* [Metricbeat](https://www.elastic.co/beats/metricbeat) collects metrics from your systems and services and is a lightweight way to send system and service statistics.
* [Heartbeat](https://www.elastic.co/beats/heartbeat) monitors services for their availability with active probing.
* [Auditbeat](https://www.elastic.co/beats/auditbeat) collects your Linux audit framework data and monitors the integrity of your files.

# Running ELK in Docker
* https://hub.docker.com/r/sebp/elk
* https://elk-docker.readthedocs.io/
<pre><code>
# docker pull sebp/elk
# sysctl vm.max_map_count
# sysctl -w vm.max_map_count=262144
# docker run -p 5601:5601 -p 9200:9200 -p 5044:5044 -it --name elk sebp/elk
</code></pre>
<pre><code>
edit /etc/sysctl.conf (to persist vm.max_map_count over reboot)
vm.max_map_count=262144
</code></pre>
* https://www.youtube.com/watch?v=U8Iq4vm2Ekk - running elk stack in docker containers
* https://github.com/justmeandopensource/elk/tree/master/docker
* https://www.elastic.co/guide/en/elasticsearch/reference/current/docker.html
