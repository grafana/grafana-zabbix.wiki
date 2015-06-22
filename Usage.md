# User’s Guide

- [Query editor](#query-editor)
 - [Filters](#filters)
 - [Scale](#scale)
- [Templated queries](#templated-queries)
 - [Templated variable editor](#templated-variable-editor)
- [Annotations](#annotations)

## Query editor
Grafana-Zabbix plugin provide query editor with standard zabbix host groups, host, applications and items selection and additional host and item filters. This allows to select multiple graphs in one query. Let's look at query editor in detail:

![Query editor](https://cloud.githubusercontent.com/assets/4932851/8271461/daa538cc-1821-11e5-81f9-518efc075ce6.png)

Group, Host, Application and Item fields allows to select appropriate zabbix objects from dropdown menu. In the simplest case just select needed item:

[![Query editor 1](https://cloud.githubusercontent.com/assets/4932851/8271740/686ecd96-182f-11e5-96dc-99e685dd8098.gif)](https://cloud.githubusercontent.com/assets/4932851/8271740/686ecd96-182f-11e5-96dc-99e685dd8098.gif)

To select multiple items from one query set Items to All:

[![query_editor_2](https://cloud.githubusercontent.com/assets/4932851/8271773/1468de10-1831-11e5-93a2-bc6990ad452a.gif)](https://cloud.githubusercontent.com/assets/4932851/8271773/1468de10-1831-11e5-93a2-bc6990ad452a.gif)

#### Filters
Use item filter to specify regex for items selection:

[![query_editor_3](https://cloud.githubusercontent.com/assets/4932851/8271774/6b862482-1831-11e5-9e7d-befd3075a5ee.gif)](https://cloud.githubusercontent.com/assets/4932851/8271774/6b862482-1831-11e5-9e7d-befd3075a5ee.gif)

You can also use regex for hosts filtering when `All` hosts selected.

#### Scale
Use `Scale` field to specify custom multiplier for metric values:

[![query_editor_4](https://cloud.githubusercontent.com/assets/4932851/8271834/8328a0c6-1834-11e5-96be-cde3a408998c.gif)](https://cloud.githubusercontent.com/assets/4932851/8271834/8328a0c6-1834-11e5-96be-cde3a408998c.gif)


[![query_editor_5](https://cloud.githubusercontent.com/assets/4932851/8273216/997fa662-186b-11e5-8507-91f2616edee7.gif)](https://cloud.githubusercontent.com/assets/4932851/8273216/997fa662-186b-11e5-8507-91f2616edee7.gif)


## Templated queries
Templates allows you to create generic dashboards that can quickly be changed to show stats for a specific group, server, application or item. See templates in action:

![templates_1](https://cloud.githubusercontent.com/assets/4932851/8271903/0a8438fc-1838-11e5-80ae-b94aced64337.gif)

#### Templated variable editor
![templates_editor](https://cloud.githubusercontent.com/assets/4932851/8271931/83aac1fa-1839-11e5-8ff6-77105118ff80.png)

`Variable values query` field needed for specifying zabbix objects request in following format:  
`Group.Host.Application.Item`  
Depending on the number of fields, query will return Groups, Hosts, Applications or Items. Wildcards are supported. Examples:  
`*` returns all groups  
`*.*` returns all hosts (from all groups)  
`Servers.*` returns all hosts in group *Servers*   
`Servers.*.*` returns all applications in group *Servers*  
`Servers.*.*.*` returns all items from hosts in group *Servers*  
`Servers.*.*.CPU*` returns all items from hosts in group *Servers* which names start from *CPU*  
`*.*.*.CPU*` returns all items from all hosts which names start from *CPU*

See this feature in action:
[![templates_2](https://cloud.githubusercontent.com/assets/4932851/8273152/ebf0eee0-1868-11e5-8fdb-dd296c2dffc1.gif)](https://cloud.githubusercontent.com/assets/4932851/8273152/ebf0eee0-1868-11e5-8fdb-dd296c2dffc1.gif)



## Annotations
Annotations allows to display Zabbix triggers events on graphs:

![Annotations](https://cloud.githubusercontent.com/assets/4932851/8288626/123c53de-1920-11e5-88c7-e5f554149413.png)

To add annotations open editor and specify Zabbix trigger name (wildcards supported):

[![annotations_1](https://cloud.githubusercontent.com/assets/4932851/8288883/9ec5b240-1921-11e5-9e0f-04d075b885e9.gif)](https://cloud.githubusercontent.com/assets/4932851/8288883/9ec5b240-1921-11e5-9e0f-04d075b885e9.gif)