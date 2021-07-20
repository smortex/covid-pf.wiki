##  Cas confirmés

```
.es(index=covid,metric=avg:confirmed_case_count).points().label("Cas confirmés").title("Cas confirmés (données brutes)")
```

## Cas actifs à 7 jours 

```
.es(index=covid,metric=avg:confirmed_case_count).subtract(.es(index=covid,metric=avg:confirmed_case_count,offset="-7d")).points().label("Cas actifs").title("Cas actifs (calculé à partir des cas confirmés)")
```

## R0 à 7 jours

```
.es(index=covid,metric=avg:confirmed_case_count,offset=+7d).subtract(.es(index=covid,metric=avg:confirmed_case_count)).divide(.es(index=covid,metric=avg:confirmed_case_count, ).subtract(.es(index=covid,metric=avg:confirmed_case_count,offset="-7d"))).points().label("R0 à 7 jours").title("R0 à 7 jours (calculé à partir des cas confirmés)").yaxis(min=0),
.value(1).label("R0 = 1")
```

## Mortalité

```
.es(*, index=covid,metric=avg:death_count).fit(carry).lines(fill=1, width=2).divide(
.es(*, index=covid,metric=avg:confirmed_case_count).fit(carry).lines(fill=1, width=2)).label("Mortalité en Polynésie Française").title("Mortalité (données au 2020-12-08)")
```

## Vaccinations

```
.es(index=covid,metric=avg:vaccinated_count).points().label("1e dose").title("Vaccinations (données brutes)"),
.es(index=covid,metric=avg:revaccinated_count).points().label("2e dose")
```

## Vaccinations en cours

```
.es(index=covid,metric=avg:vaccinated_count).points().label("1e dose reçue, en attente de la seconde").subtract(.es(index=covid,metric=avg:revaccinated_count)).title("Vaccinations en cours")
```

## Population vaccinée

```
.es(index=covid,metric=avg:revaccinated_count).divide(290918).multiply(100).points().label("Pourcentage de la population vaccinée")
```