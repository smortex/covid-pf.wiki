This dashboard was exported with:
```
curl --basic --user admin:admin 'http://localhost:5601/api/opensearch-dashboards/dashboards/export?dashboard=cbd03fc0-f63e-11eb-8fee-fda0e8598985'
```

(Try to) import it with:

```
curl --basic --user admin:admin -XPOST -H 'osd-xsrf: true' -H 'Content-Type: application/json' 'http://localhost:5601/api/opensearch-dashboards/dashboards/import' -d @/path/to/json
```

Dashboard payload.

```json
{
  "version": "1.0.0",
  "objects": [
    {
      "id": "cbd03fc0-f63e-11eb-8fee-fda0e8598985",
      "type": "dashboard",
      "namespaces": [
        "default"
      ],
      "updated_at": "2021-08-05T23:01:59.354Z",
      "version": "WzE0NSwxXQ==",
      "attributes": {
        "title": "COVID en Polynésie Française",
        "hits": 0,
        "description": "",
        "panelsJSON": "[{\"version\":\"1.0.0\",\"gridData\":{\"x\":0,\"y\":0,\"w\":24,\"h\":15,\"i\":\"a5595a3d-e3bf-4a36-b8f5-ecc0a67aafde\"},\"panelIndex\":\"a5595a3d-e3bf-4a36-b8f5-ecc0a67aafde\",\"embeddableConfig\":{},\"panelRefName\":\"panel_0\"},{\"version\":\"1.0.0\",\"gridData\":{\"x\":24,\"y\":0,\"w\":24,\"h\":15,\"i\":\"774c8391-f048-4743-9251-164250038120\"},\"panelIndex\":\"774c8391-f048-4743-9251-164250038120\",\"embeddableConfig\":{},\"panelRefName\":\"panel_1\"},{\"version\":\"1.0.0\",\"gridData\":{\"x\":0,\"y\":30,\"w\":24,\"h\":15,\"i\":\"28fd32c2-4294-4e34-8e41-ba790ef6e401\"},\"panelIndex\":\"28fd32c2-4294-4e34-8e41-ba790ef6e401\",\"embeddableConfig\":{},\"panelRefName\":\"panel_2\"},{\"version\":\"1.0.0\",\"gridData\":{\"x\":24,\"y\":15,\"w\":24,\"h\":15,\"i\":\"3dbd713b-d4ac-4239-9ad5-5ef0a1701518\"},\"panelIndex\":\"3dbd713b-d4ac-4239-9ad5-5ef0a1701518\",\"embeddableConfig\":{},\"panelRefName\":\"panel_3\"},{\"version\":\"1.0.0\",\"gridData\":{\"x\":0,\"y\":15,\"w\":24,\"h\":15,\"i\":\"dc75da6a-aed1-4bd5-b0c6-63ba0ea31d6e\"},\"panelIndex\":\"dc75da6a-aed1-4bd5-b0c6-63ba0ea31d6e\",\"embeddableConfig\":{},\"panelRefName\":\"panel_4\"},{\"version\":\"1.0.0\",\"gridData\":{\"x\":24,\"y\":30,\"w\":24,\"h\":15,\"i\":\"109d8c51-e151-417e-ab9a-983206548504\"},\"panelIndex\":\"109d8c51-e151-417e-ab9a-983206548504\",\"embeddableConfig\":{},\"panelRefName\":\"panel_5\"},{\"version\":\"1.0.0\",\"gridData\":{\"x\":0,\"y\":45,\"w\":24,\"h\":15,\"i\":\"d05ad004-29a4-4f89-ba5e-df5abec235d8\"},\"panelIndex\":\"d05ad004-29a4-4f89-ba5e-df5abec235d8\",\"embeddableConfig\":{},\"panelRefName\":\"panel_6\"},{\"version\":\"1.0.0\",\"gridData\":{\"x\":24,\"y\":45,\"w\":24,\"h\":15,\"i\":\"d6d510a0-bede-4195-9ac2-67c6604b4273\"},\"panelIndex\":\"d6d510a0-bede-4195-9ac2-67c6604b4273\",\"embeddableConfig\":{},\"panelRefName\":\"panel_7\"},{\"version\":\"1.0.0\",\"gridData\":{\"x\":0,\"y\":60,\"w\":24,\"h\":15,\"i\":\"48233f53-702f-4e9d-a4d9-7aff6f2ce9e5\"},\"panelIndex\":\"48233f53-702f-4e9d-a4d9-7aff6f2ce9e5\",\"embeddableConfig\":{},\"panelRefName\":\"panel_8\"}]",
        "optionsJSON": "{\"hidePanelTitles\":false,\"useMargins\":true}",
        "version": 1,
        "timeRestore": false,
        "kibanaSavedObjectMeta": {
          "searchSourceJSON": "{\"query\":{\"language\":\"kuery\",\"query\":\"\"},\"filter\":[]}"
        }
      },
      "references": [
        {
          "name": "panel_0",
          "type": "visualization",
          "id": "6be5eac0-f63d-11eb-8fee-fda0e8598985"
        },
        {
          "name": "panel_1",
          "type": "visualization",
          "id": "0d3aba90-f63e-11eb-8fee-fda0e8598985"
        },
        {
          "name": "panel_2",
          "type": "visualization",
          "id": "a7df0bf0-f63e-11eb-8fee-fda0e8598985"
        },
        {
          "name": "panel_3",
          "type": "visualization",
          "id": "967aa4b0-f63d-11eb-8fee-fda0e8598985"
        },
        {
          "name": "panel_4",
          "type": "visualization",
          "id": "7850a0c0-f63d-11eb-8fee-fda0e8598985"
        },
        {
          "name": "panel_5",
          "type": "visualization",
          "id": "16c66a50-f62f-11eb-8fee-fda0e8598985"
        },
        {
          "name": "panel_6",
          "type": "visualization",
          "id": "8263f940-f63d-11eb-8fee-fda0e8598985"
        },
        {
          "name": "panel_7",
          "type": "visualization",
          "id": "b8ae22f0-f63d-11eb-8fee-fda0e8598985"
        },
        {
          "name": "panel_8",
          "type": "visualization",
          "id": "8ce3a820-f63d-11eb-8fee-fda0e8598985"
        }
      ],
      "migrationVersion": {
        "dashboard": "7.9.3"
      }
    },
    {
      "id": "6be5eac0-f63d-11eb-8fee-fda0e8598985",
      "type": "visualization",
      "namespaces": [
        "default"
      ],
      "updated_at": "2021-08-05T22:35:22.859Z",
      "version": "WzEzNCwxXQ==",
      "attributes": {
        "title": "Cas confirmés",
        "visState": "{\"title\":\"Cas confirmés\",\"type\":\"timelion\",\"aggs\":[],\"params\":{\"expression\":\".es(index=covid,metric=avg:confirmed_case_count).points().label(\\\"Cas confirmés\\\").title(\\\"Cas confirmés (données brutes)\\\")\",\"interval\":\"auto\"}}",
        "uiStateJSON": "{}",
        "description": "",
        "version": 1,
        "kibanaSavedObjectMeta": {
          "searchSourceJSON": "{\"query\":{\"query\":\"\",\"language\":\"kuery\"},\"filter\":[]}"
        }
      },
      "references": [],
      "migrationVersion": {
        "visualization": "7.10.0"
      }
    },
    {
      "id": "0d3aba90-f63e-11eb-8fee-fda0e8598985",
      "type": "visualization",
      "namespaces": [
        "default"
      ],
      "updated_at": "2021-08-05T22:39:53.528Z",
      "version": "WzE0MSwxXQ==",
      "attributes": {
        "title": " Vaccinations",
        "visState": "{\"title\":\" Vaccinations\",\"type\":\"timelion\",\"aggs\":[],\"params\":{\"expression\":\".es(index=covid,metric=avg:vaccinated_count).points().label(\\\"1e dose\\\").title(\\\"Vaccinations (données brutes)\\\"),\\n.es(index=covid,metric=avg:revaccinated_count).points().label(\\\"2e dose\\\")\",\"interval\":\"auto\"}}",
        "uiStateJSON": "{}",
        "description": "",
        "version": 1,
        "kibanaSavedObjectMeta": {
          "searchSourceJSON": "{\"query\":{\"query\":\"\",\"language\":\"kuery\"},\"filter\":[]}"
        }
      },
      "references": [],
      "migrationVersion": {
        "visualization": "7.10.0"
      }
    },
    {
      "id": "a7df0bf0-f63e-11eb-8fee-fda0e8598985",
      "type": "visualization",
      "namespaces": [
        "default"
      ],
      "updated_at": "2021-08-05T22:44:12.975Z",
      "version": "WzE0MywxXQ==",
      "attributes": {
        "title": "Cas confirmés et décès",
        "visState": "{\"title\":\"Cas confirmés et décès\",\"type\":\"line\",\"aggs\":[{\"id\":\"1\",\"enabled\":true,\"type\":\"max\",\"params\":{\"field\":\"confirmed_case_count\",\"customLabel\":\"Cas confirmés\"},\"schema\":\"metric\"},{\"id\":\"2\",\"enabled\":true,\"type\":\"date_histogram\",\"params\":{\"field\":\"@timestamp\",\"timeRange\":{\"from\":\"now-17M\",\"to\":\"now\"},\"useNormalizedOpenSearchInterval\":true,\"scaleMetricValues\":false,\"interval\":\"w\",\"drop_partials\":false,\"min_doc_count\":1,\"extended_bounds\":{},\"customLabel\":\"Date\"},\"schema\":\"segment\"},{\"id\":\"3\",\"enabled\":true,\"type\":\"max\",\"params\":{\"field\":\"death_count\",\"customLabel\":\"Décès\"},\"schema\":\"metric\"}],\"params\":{\"type\":\"line\",\"grid\":{\"categoryLines\":false},\"categoryAxes\":[{\"id\":\"CategoryAxis-1\",\"type\":\"category\",\"position\":\"bottom\",\"show\":true,\"style\":{},\"scale\":{\"type\":\"linear\"},\"labels\":{\"show\":true,\"filter\":true,\"truncate\":100},\"title\":{}}],\"valueAxes\":[{\"id\":\"ValueAxis-1\",\"name\":\"LeftAxis-1\",\"type\":\"value\",\"position\":\"left\",\"show\":true,\"style\":{},\"scale\":{\"type\":\"log\",\"mode\":\"normal\"},\"labels\":{\"show\":true,\"rotate\":0,\"filter\":false,\"truncate\":100},\"title\":{\"text\":\"Cas confirmés\"}}],\"seriesParams\":[{\"show\":true,\"type\":\"line\",\"mode\":\"normal\",\"data\":{\"label\":\"Cas confirmés\",\"id\":\"1\"},\"valueAxis\":\"ValueAxis-1\",\"drawLinesBetweenPoints\":true,\"lineWidth\":2,\"interpolate\":\"step-after\",\"showCircles\":false},{\"show\":true,\"type\":\"line\",\"mode\":\"normal\",\"data\":{\"id\":\"3\",\"label\":\"Décès\"},\"valueAxis\":\"ValueAxis-1\",\"drawLinesBetweenPoints\":true,\"lineWidth\":2,\"interpolate\":\"step-after\",\"showCircles\":false}],\"addTooltip\":true,\"addLegend\":true,\"legendPosition\":\"right\",\"times\":[],\"addTimeMarker\":false,\"labels\":{},\"thresholdLine\":{\"show\":false,\"value\":10,\"width\":1,\"style\":\"full\",\"color\":\"#E7664C\"}}}",
        "uiStateJSON": "{}",
        "description": "",
        "version": 1,
        "kibanaSavedObjectMeta": {
          "searchSourceJSON": "{\"query\":{\"query\":\"\",\"language\":\"kuery\"},\"filter\":[],\"indexRefName\":\"kibanaSavedObjectMeta.searchSourceJSON.index\"}"
        }
      },
      "references": [
        {
          "name": "kibanaSavedObjectMeta.searchSourceJSON.index",
          "type": "index-pattern",
          "id": "e17deea0-f62d-11eb-8fee-fda0e8598985"
        }
      ],
      "migrationVersion": {
        "visualization": "7.10.0"
      }
    },
    {
      "id": "967aa4b0-f63d-11eb-8fee-fda0e8598985",
      "type": "visualization",
      "namespaces": [
        "default"
      ],
      "updated_at": "2021-08-05T22:36:52.575Z",
      "version": "WzEzOSwxXQ==",
      "attributes": {
        "title": " Vaccinations en cours",
        "visState": "{\"title\":\" Vaccinations en cours\",\"type\":\"timelion\",\"aggs\":[],\"params\":{\"expression\":\".es(index=covid,metric=avg:vaccinated_count).points().label(\\\"1e dose reçue, en attente de la seconde\\\").subtract(.es(index=covid,metric=avg:revaccinated_count)).title(\\\"Vaccinations en cours\\\")\",\"interval\":\"auto\"}}",
        "uiStateJSON": "{}",
        "description": "",
        "version": 1,
        "kibanaSavedObjectMeta": {
          "searchSourceJSON": "{\"query\":{\"query\":\"\",\"language\":\"kuery\"},\"filter\":[]}"
        }
      },
      "references": [],
      "migrationVersion": {
        "visualization": "7.10.0"
      }
    },
    {
      "id": "7850a0c0-f63d-11eb-8fee-fda0e8598985",
      "type": "visualization",
      "namespaces": [
        "default"
      ],
      "updated_at": "2021-08-05T22:35:43.692Z",
      "version": "WzEzNSwxXQ==",
      "attributes": {
        "title": " Cas actifs à 7 jours",
        "visState": "{\"title\":\" Cas actifs à 7 jours\",\"type\":\"timelion\",\"aggs\":[],\"params\":{\"expression\":\".es(index=covid,metric=avg:confirmed_case_count).subtract(.es(index=covid,metric=avg:confirmed_case_count,offset=\\\"-7d\\\")).points().label(\\\"Cas actifs\\\").title(\\\"Cas actifs (calculé à partir des cas confirmés)\\\")\",\"interval\":\"auto\"}}",
        "uiStateJSON": "{}",
        "description": "",
        "version": 1,
        "kibanaSavedObjectMeta": {
          "searchSourceJSON": "{\"query\":{\"query\":\"\",\"language\":\"kuery\"},\"filter\":[]}"
        }
      },
      "references": [],
      "migrationVersion": {
        "visualization": "7.10.0"
      }
    },
    {
      "id": "16c66a50-f62f-11eb-8fee-fda0e8598985",
      "type": "visualization",
      "namespaces": [
        "default"
      ],
      "updated_at": "2021-08-05T22:40:32.826Z",
      "version": "WzE0MiwxXQ==",
      "attributes": {
        "title": "Nouveaux cas",
        "visState": "{\"title\":\"Nouveaux cas\",\"type\":\"histogram\",\"aggs\":[{\"id\":\"1\",\"enabled\":true,\"type\":\"serial_diff\",\"params\":{\"metricAgg\":\"custom\",\"customMetric\":{\"id\":\"1-metric\",\"enabled\":true,\"type\":\"max\",\"params\":{\"field\":\"confirmed_case_count\"}},\"customLabel\":\"Nouveaux cas\"},\"schema\":\"metric\"},{\"id\":\"2\",\"enabled\":true,\"type\":\"date_histogram\",\"params\":{\"field\":\"@timestamp\",\"timeRange\":{\"from\":\"now-1y\",\"to\":\"now\"},\"useNormalizedOpenSearchInterval\":true,\"scaleMetricValues\":false,\"interval\":\"auto\",\"drop_partials\":false,\"min_doc_count\":0,\"extended_bounds\":{}},\"schema\":\"segment\"}],\"params\":{\"type\":\"histogram\",\"grid\":{\"categoryLines\":false},\"categoryAxes\":[{\"id\":\"CategoryAxis-1\",\"type\":\"category\",\"position\":\"bottom\",\"show\":true,\"style\":{},\"scale\":{\"type\":\"linear\"},\"labels\":{\"show\":true,\"filter\":true,\"truncate\":100},\"title\":{}}],\"valueAxes\":[{\"id\":\"ValueAxis-1\",\"name\":\"LeftAxis-1\",\"type\":\"value\",\"position\":\"left\",\"show\":true,\"style\":{},\"scale\":{\"type\":\"log\",\"mode\":\"normal\"},\"labels\":{\"show\":true,\"rotate\":0,\"filter\":false,\"truncate\":100},\"title\":{\"text\":\"Nouveaux cas\"}}],\"seriesParams\":[{\"show\":true,\"type\":\"histogram\",\"mode\":\"stacked\",\"data\":{\"label\":\"Nouveaux cas\",\"id\":\"1\"},\"valueAxis\":\"ValueAxis-1\",\"drawLinesBetweenPoints\":true,\"lineWidth\":2,\"showCircles\":true}],\"addTooltip\":true,\"addLegend\":true,\"legendPosition\":\"right\",\"times\":[],\"addTimeMarker\":false,\"labels\":{\"show\":false},\"thresholdLine\":{\"show\":false,\"value\":10,\"width\":1,\"style\":\"full\",\"color\":\"#E7664C\"}}}",
        "uiStateJSON": "{}",
        "description": "",
        "version": 1,
        "kibanaSavedObjectMeta": {
          "searchSourceJSON": "{\"query\":{\"query\":\"\",\"language\":\"kuery\"},\"filter\":[],\"indexRefName\":\"kibanaSavedObjectMeta.searchSourceJSON.index\"}"
        }
      },
      "references": [
        {
          "name": "kibanaSavedObjectMeta.searchSourceJSON.index",
          "type": "index-pattern",
          "id": "e17deea0-f62d-11eb-8fee-fda0e8598985"
        }
      ],
      "migrationVersion": {
        "visualization": "7.10.0"
      }
    },
    {
      "id": "8263f940-f63d-11eb-8fee-fda0e8598985",
      "type": "visualization",
      "namespaces": [
        "default"
      ],
      "updated_at": "2021-08-05T22:36:00.595Z",
      "version": "WzEzNiwxXQ==",
      "attributes": {
        "title": "R0 à 7 jours",
        "visState": "{\"title\":\"R0 à 7 jours\",\"type\":\"timelion\",\"aggs\":[],\"params\":{\"expression\":\".es(index=covid,metric=avg:confirmed_case_count,offset=+7d).subtract(.es(index=covid,metric=avg:confirmed_case_count)).divide(.es(index=covid,metric=avg:confirmed_case_count, ).subtract(.es(index=covid,metric=avg:confirmed_case_count,offset=\\\"-7d\\\"))).points().label(\\\"R0 à 7 jours\\\").title(\\\"R0 à 7 jours (calculé à partir des cas confirmés)\\\").yaxis(min=0),\\n.value(1).label(\\\"R0 = 1\\\")\",\"interval\":\"auto\"}}",
        "uiStateJSON": "{}",
        "description": "",
        "version": 1,
        "kibanaSavedObjectMeta": {
          "searchSourceJSON": "{\"query\":{\"query\":\"\",\"language\":\"kuery\"},\"filter\":[]}"
        }
      },
      "references": [],
      "migrationVersion": {
        "visualization": "7.10.0"
      }
    },
    {
      "id": "b8ae22f0-f63d-11eb-8fee-fda0e8598985",
      "type": "visualization",
      "namespaces": [
        "default"
      ],
      "updated_at": "2021-08-05T22:37:31.679Z",
      "version": "WzE0MCwxXQ==",
      "attributes": {
        "title": "Population vaccinée",
        "visState": "{\"title\":\"Population vaccinée\",\"type\":\"timelion\",\"aggs\":[],\"params\":{\"expression\":\".es(index=covid,metric=avg:vaccinated_count).divide(290918).multiply(100).points().label(\\\"Pourcentage de la population partiellement vaccinée\\\"),\\n.es(index=covid,metric=avg:revaccinated_count).divide(290918).multiply(100).points().label(\\\"Pourcentage de la population vaccinée\\\")\",\"interval\":\"auto\"}}",
        "uiStateJSON": "{}",
        "description": "",
        "version": 1,
        "kibanaSavedObjectMeta": {
          "searchSourceJSON": "{\"query\":{\"query\":\"\",\"language\":\"kuery\"},\"filter\":[]}"
        }
      },
      "references": [],
      "migrationVersion": {
        "visualization": "7.10.0"
      }
    },
    {
      "id": "8ce3a820-f63d-11eb-8fee-fda0e8598985",
      "type": "visualization",
      "namespaces": [
        "default"
      ],
      "updated_at": "2021-08-05T22:36:18.210Z",
      "version": "WzEzNywxXQ==",
      "attributes": {
        "title": "Mortalité",
        "visState": "{\"title\":\"Mortalité\",\"type\":\"timelion\",\"aggs\":[],\"params\":{\"expression\":\".es(*, index=covid,metric=avg:death_count).fit(carry).lines(fill=1, width=2).divide(\\n.es(*, index=covid,metric=avg:confirmed_case_count).fit(carry).lines(fill=1, width=2)).label(\\\"Mortalité en Polynésie Française\\\").title(\\\"Mortalité (données au 2020-12-08)\\\")\",\"interval\":\"auto\"}}",
        "uiStateJSON": "{}",
        "description": "",
        "version": 1,
        "kibanaSavedObjectMeta": {
          "searchSourceJSON": "{\"query\":{\"query\":\"\",\"language\":\"kuery\"},\"filter\":[]}"
        }
      },
      "references": [],
      "migrationVersion": {
        "visualization": "7.10.0"
      }
    },
    {
      "id": "e17deea0-f62d-11eb-8fee-fda0e8598985",
      "type": "index-pattern",
      "namespaces": [
        "default"
      ],
      "updated_at": "2021-08-05T20:44:08.202Z",
      "version": "WzEsMV0=",
      "attributes": {
        "title": "covid*",
        "timeFieldName": "@timestamp",
        "fields": "[{\"count\":0,\"name\":\"@timestamp\",\"type\":\"date\",\"esTypes\":[\"date\"],\"scripted\":false,\"searchable\":true,\"aggregatable\":true,\"readFromDocValues\":true},{\"count\":0,\"name\":\"_id\",\"type\":\"string\",\"esTypes\":[\"_id\"],\"scripted\":false,\"searchable\":true,\"aggregatable\":true,\"readFromDocValues\":false},{\"count\":0,\"name\":\"_index\",\"type\":\"string\",\"esTypes\":[\"_index\"],\"scripted\":false,\"searchable\":true,\"aggregatable\":true,\"readFromDocValues\":false},{\"count\":0,\"name\":\"_score\",\"type\":\"number\",\"scripted\":false,\"searchable\":false,\"aggregatable\":false,\"readFromDocValues\":false},{\"count\":0,\"name\":\"_source\",\"type\":\"_source\",\"esTypes\":[\"_source\"],\"scripted\":false,\"searchable\":false,\"aggregatable\":false,\"readFromDocValues\":false},{\"count\":0,\"name\":\"_type\",\"type\":\"string\",\"esTypes\":[\"_type\"],\"scripted\":false,\"searchable\":true,\"aggregatable\":true,\"readFromDocValues\":false},{\"count\":0,\"name\":\"active_case_count\",\"type\":\"number\",\"esTypes\":[\"long\"],\"scripted\":false,\"searchable\":true,\"aggregatable\":true,\"readFromDocValues\":true},{\"count\":0,\"name\":\"confirmed_case_count\",\"type\":\"number\",\"esTypes\":[\"long\"],\"scripted\":false,\"searchable\":true,\"aggregatable\":true,\"readFromDocValues\":true},{\"count\":0,\"name\":\"curred_case_count\",\"type\":\"number\",\"esTypes\":[\"long\"],\"scripted\":false,\"searchable\":true,\"aggregatable\":true,\"readFromDocValues\":true},{\"count\":0,\"name\":\"death_count\",\"type\":\"number\",\"esTypes\":[\"long\"],\"scripted\":false,\"searchable\":true,\"aggregatable\":true,\"readFromDocValues\":true},{\"count\":0,\"name\":\"hospitalization_count\",\"type\":\"number\",\"esTypes\":[\"long\"],\"scripted\":false,\"searchable\":true,\"aggregatable\":true,\"readFromDocValues\":true},{\"count\":0,\"name\":\"hospitalization_mean_age\",\"type\":\"number\",\"esTypes\":[\"long\"],\"scripted\":false,\"searchable\":true,\"aggregatable\":true,\"readFromDocValues\":true},{\"count\":0,\"name\":\"intensive_care_count\",\"type\":\"number\",\"esTypes\":[\"long\"],\"scripted\":false,\"searchable\":true,\"aggregatable\":true,\"readFromDocValues\":true},{\"count\":0,\"name\":\"mean_age\",\"type\":\"number\",\"esTypes\":[\"long\"],\"scripted\":false,\"searchable\":true,\"aggregatable\":true,\"readFromDocValues\":true},{\"count\":0,\"name\":\"revaccinated_count\",\"type\":\"number\",\"esTypes\":[\"long\"],\"scripted\":false,\"searchable\":true,\"aggregatable\":true,\"readFromDocValues\":true},{\"count\":0,\"name\":\"source\",\"type\":\"string\",\"esTypes\":[\"text\"],\"scripted\":false,\"searchable\":true,\"aggregatable\":false,\"readFromDocValues\":false},{\"count\":0,\"name\":\"source.keyword\",\"type\":\"string\",\"esTypes\":[\"keyword\"],\"scripted\":false,\"searchable\":true,\"aggregatable\":true,\"readFromDocValues\":true,\"subType\":{\"multi\":{\"parent\":\"source\"}}},{\"count\":0,\"name\":\"suspect_case_count\",\"type\":\"number\",\"esTypes\":[\"long\"],\"scripted\":false,\"searchable\":true,\"aggregatable\":true,\"readFromDocValues\":true},{\"count\":0,\"name\":\"test_count\",\"type\":\"number\",\"esTypes\":[\"long\"],\"scripted\":false,\"searchable\":true,\"aggregatable\":true,\"readFromDocValues\":true},{\"count\":0,\"name\":\"vaccinated_count\",\"type\":\"number\",\"esTypes\":[\"long\"],\"scripted\":false,\"searchable\":true,\"aggregatable\":true,\"readFromDocValues\":true}]"
      },
      "references": [],
      "migrationVersion": {
        "index-pattern": "7.6.0"
      }
    }
  ]
}
```