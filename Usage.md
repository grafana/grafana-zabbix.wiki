# User’s Guide

- [Query editor](#query-editor)
 - [Filters](#filters)
 - [Scale](#scale)
 - [Max data points](#max-data-points)
 - [IT services](#it-services)
- [Templates](#templates)
 - [Templated variable editor](#templated-variable-editor)
 - [Creating templated dashboard](#creating-templated-dashboard)
- [Annotations](#annotations)

## Query editor
Grafana-Zabbix plugin provide query editor with standard zabbix host groups, host, applications and items selection and additional host and item filters. This allows to select multiple graphs in one query. Let's look at query editor in detail:

![Query editor](https://cloud.githubusercontent.com/assets/4932851/8271461/daa538cc-1821-11e5-81f9-518efc075ce6.png)

Group, Host, Application and Item fields allows to select appropriate zabbix objects from dropdown menu. In the simplest case just select needed item:

[![Query editor 1](https://cloud.githubusercontent.com/assets/4932851/8271740/686ecd96-182f-11e5-96dc-99e685dd8098.gif)](https://cloud.githubusercontent.com/assets/4932851/8271740/686ecd96-182f-11e5-96dc-99e685dd8098.gif)

To select multiple items from one query set Items to All:

[![query_editor_2](https://cloud.githubusercontent.com/assets/4932851/8271773/1468de10-1831-11e5-93a2-bc6990ad452a.gif)](https://cloud.githubusercontent.com/assets/4932851/8271773/1468de10-1831-11e5-93a2-bc6990ad452a.gif)

### Filters
Use item filter to specify regex for items selection:

[![query_editor_3](https://cloud.githubusercontent.com/assets/4932851/8271774/6b862482-1831-11e5-9e7d-befd3075a5ee.gif)](https://cloud.githubusercontent.com/assets/4932851/8271774/6b862482-1831-11e5-9e7d-befd3075a5ee.gif)

Also you can use regex for hosts filtering when `All` hosts selected.

#### Variables in filters
Filters support templated variables as a part of regex. Use this feature for extremely flexible filtering!

Select `custom` variable type and specify values separated by comma.

![templated regex](https://cloud.githubusercontent.com/assets/4932851/8528828/725a77ce-241e-11e5-89eb-a64846f8b1ed.png)

Then use this variable in host or item filter.

![templated_regex](https://cloud.githubusercontent.com/assets/4932851/8529125/b60a48d0-2420-11e5-922f-f1dd3fe06204.gif)


### Scale
Use `Scale` field to specify custom multiplier for metric values:

[![query_editor_4](https://cloud.githubusercontent.com/assets/4932851/8271834/8328a0c6-1834-11e5-96be-cde3a408998c.gif)](https://cloud.githubusercontent.com/assets/4932851/8271834/8328a0c6-1834-11e5-96be-cde3a408998c.gif)


[![query_editor_5](https://cloud.githubusercontent.com/assets/4932851/8273216/997fa662-186b-11e5-8507-91f2616edee7.gif)](https://cloud.githubusercontent.com/assets/4932851/8273216/997fa662-186b-11e5-8507-91f2616edee7.gif)

### Max data points
Grafana-Zabbix plugin uses maxDataPoints parameter to consolidate the real number of values down to this number.

[![max_data_points_1](https://cloud.githubusercontent.com/assets/4932851/8531177/373a832c-242e-11e5-80f4-8c95aa6a667d.gif)](https://cloud.githubusercontent.com/assets/4932851/8531177/373a832c-242e-11e5-80f4-8c95aa6a667d.gif)

[![max_data_points_2](https://cloud.githubusercontent.com/assets/4932851/8531178/373b668e-242e-11e5-947b-9935d9419b67.gif)](https://cloud.githubusercontent.com/assets/4932851/8531178/373b668e-242e-11e5-947b-9935d9419b67.gif)

### IT services
Select `IT services` in menu to switch into IT service editor mode:

![2015-07-27 19-17-21 grafana - query editor - google chrome](https://cloud.githubusercontent.com/assets/4932851/8911308/433ff262-3494-11e5-8145-b4eb250d777a.png)


## Templates
Templates allows you to create generic dashboards that can quickly be changed to show stats for a specific group, server, application or item. Look at templates in action:

[![templated_dashboard](https://cloud.githubusercontent.com/assets/4932851/8312492/7f286c38-19e5-11e5-8c19-1b9e97292b06.gif)](https://cloud.githubusercontent.com/assets/4932851/8312492/7f286c38-19e5-11e5-8c19-1b9e97292b06.gif)

### Templated variable editor
![templates_editor](https://cloud.githubusercontent.com/assets/4932851/8271931/83aac1fa-1839-11e5-8ff6-77105118ff80.png)

`Variable values query` field needed for specifying zabbix objects request in following format:  
`Group.Host.Application.Item`  
Depending on the number of fields, query will return Groups, Hosts, Applications or Items. Examples:  
- `*` returns all groups  
- `*.*` returns all hosts (from all groups)  
- `Servers.*` returns all hosts in group *Servers*   
- `Servers.*.*` returns all applications in group *Servers*  
- `Servers.*.*.*` returns all items from hosts in group *Servers*  

You can also filter returned result by regex:

![Templates_regex](https://cloud.githubusercontent.com/assets/4932851/8356318/42a1df96-1b5d-11e5-8096-2e33ed7a7d58.png)

### Creating templated dashboard
Open dashboard settings and select `Templating`

![Templated dashboard](https://cloud.githubusercontent.com/assets/4932851/8314063/b4c3f7b8-19ef-11e5-8c28-b539df868111.png)

Add new variable, for example, `group`. Specify templated variable query (set `*` to request all groups). Select `All option` for adding `All` entry to list of variable values.

![Templated dashboard](https://cloud.githubusercontent.com/assets/4932851/8314164/58a0186c-19f0-11e5-96b6-ba9d8d5a6992.png)

Then add variable `host`. You can use previously added variables in request - this is very powerful feature of Grafana templates. Set query as `$group.*`. In this case when you change `$group` variable at dashboard `$host` will return only hosts belongs to selected group.

![Templated dashboard](https://cloud.githubusercontent.com/assets/4932851/8314146/402f0c34-19f0-11e5-93d5-8473b103cdb9.png)

![Templated dashboard](https://cloud.githubusercontent.com/assets/4932851/8314447/4431f61e-19f2-11e5-9f2e-8bc9e652d67d.png)

Then add graph to dashboard and select `$group` and `$host` as Group and Host accordingly.

![Templated dashboard](https://cloud.githubusercontent.com/assets/4932851/8314598/1db21766-19f3-11e5-92bb-bc5f20978b3c.png)

Change `$host` or `$group` and see result!

![Templated dashboard](https://cloud.githubusercontent.com/assets/4932851/8314676/ad83de1a-19f3-11e5-8c24-f6127c65635d.png)

## Annotations
Annotations allows to display Zabbix triggers events on graphs:

![Annotations](https://cloud.githubusercontent.com/assets/4932851/8288626/123c53de-1920-11e5-88c7-e5f554149413.png)

To add annotations open editor and specify Zabbix trigger name (wildcards supported):

[![annotations_1](https://cloud.githubusercontent.com/assets/4932851/8288883/9ec5b240-1921-11e5-9e0f-04d075b885e9.gif)](https://cloud.githubusercontent.com/assets/4932851/8288883/9ec5b240-1921-11e5-9e0f-04d075b885e9.gif)