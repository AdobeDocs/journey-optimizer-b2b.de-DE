---
title: Web-Interaktions-Dashboard
description: Analysieren Sie das Verhalten der Web-Besucher mit Seitenansichtsanalysen, regionalen Einblicken und der Branchensegmentierung, um Ihre Inhaltsstrategie zu optimieren.
feature: Dashboards, Landing Pages
level: Beginner
role: User
exl-id: 9d067d68-fd35-4b1e-9f23-7fbb6c33ad75
autotag-review: 2026-03-30T22:41:52.137Z
TQID: 'https://experienceleague.adobe.com/Uq-9dwXH-k9Y0jmVDXoSfI29i-8gw384J8dXTG07EZk'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: f979fe0e-02fe-4599-b492-7b3df1d4e7dc
    internal-label: Intelligent Insights
  - id: 7da10825-0f0b-5df3-8450-465ae8d76951
    internal-label: Dashboards
  - id: e666e996-b2cf-4c45-8fc2-1c625212abab
    internal-label: Content management
subfeature_v2:
  - id: a96755d6-1f54-4f3f-a971-d31f83705ab7
    internal-label: Landing pages
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 33d5362f38ad8230c124c787ec99f70ce63447c4
workflow-type: tm+mt
source-wordcount: '605'
ht-degree: 13%
---
# Web-Interaktions-Dashboard

Verwenden Sie das Dashboard für Web-Interaktionen in [!DNL Adobe Journey Optimizer B2B Edition], um zu verstehen, wie Besucher mit Ihren Web-Seiten interagieren. Überprüfen Sie Seitenansichten, den Anteil der Ansichten bekannter und unbekannter Besucher und die Aktivität nach Kontoregion und Branche.

Um auf das Dashboard _Web-Interaktion_ zuzugreifen, wählen Sie das Element **[!UICONTROL Dashboard]** in der linken Navigationsleiste aus. Wählen Sie dann die Registerkarte **[!UICONTROL Web-Interaktion]** oben auf der Seite aus.

![Web-Interaktions-Dashboard](./assets/web-engagement-dashboard.png){width="700" zoomable="yes"}

## Dashboard-Population {#dashboard-population}

Das Dashboard zählt Seitenansichten, einschließlich Wiederholungsansichten desselben Besuchers. Seitenansichten insgesamt sind die Aktivitätszahlen, nicht die Anzahl der Unique Visitors. Die Prozentsätze bekannter und unbekannter Besucher geben den Anteil jeder Gruppe an den Seitenansichten an.

Für die Kontoregion und die Branchendiagramme ist eine aktive Kontoverknüpfung erforderlich. Sie enthalten möglicherweise nicht alle Ansichten, die in [Top-Seitenansichten](#top-page-views) angezeigt werden.

Im Gegensatz zum Dashboard [Interaktionsübersicht](./engagement-dashboard.md), das verschiedene Konten, Einkaufsgruppen und Personen mit übereinstimmender Aktivität zählt, misst dieses Dashboard das Volumen der Web-Aktivität. Die beiden Dashboards messen verschiedene Aspekte der Interaktion, sodass ihre Gesamtwerte nicht direkt vergleichbar sind.

## Filtern der Daten {#filter-data}

Klicken Sie oben links auf das Symbol _Filter_ ( ![Filtersymbol](../assets/do-not-localize/icon-filter.svg) ), um die angezeigten Daten mit einem der folgenden Attribute zu filtern:

* **[!UICONTROL Kontoregion]** - Filtert die Daten nach einer oder mehreren ausgewählten geografischen Regionen, die mit Konten verknüpft sind.
* **[!UICONTROL Kontenindustrie]** - Filtert die Daten nach einer oder mehreren ausgewählten Branchenklassifizierungen, die mit Konten verknüpft sind.
* **[!UICONTROL Datumsbereich]** - Filtert die Daten nach dem ausgewählten Datumsbereich. Der Standardbereich ist das aktuelle Datum.

![Die angezeigten Daten nach Attributen filtern](./assets/web-engagement-dashboard-filters-dialog.png){width="500"}

Select gibt für jedes Attribut so viele Werte an, wie Sie zum Filtern der Daten verwenden möchten, und klickt auf **[!UICONTROL Anwenden]**.

## [!UICONTROL Top-Seitenansichten] {#top-page-views}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_top_page_views"
>title="Top-Seitenansichten"
>abstract="Die am häufigsten aufgerufenen Seiten auf Ihrer Website. Diese helfen Ihnen dabei, zu identifizieren, welcher Content den meisten Traffic generiert.&#x200B;"

Diese Tabelle zeigt die 10 am häufigsten angezeigten Web-Seiten an, damit Sie ermitteln können, welche Inhalte bei Besuchern am beliebtesten sind. Die Daten umfassen:

| Spalte | Beschreibung |
| ------ | ----------- |
| Seitenname | Der Name oder Titel der Web-Seite. |
| Anzeigen gesamt | Die Gesamtzahl der Besuche der Seite, einschließlich der Wiederholungsansichten desselben Besuchers. |
| Bekannte Besucher (%) | Der Prozentsatz der Seitenansichten, die bekannten (identifizierten) Besuchern zugeordnet werden. |
| Unbekannte Besucher (%) | Der Prozentsatz der Seitenansichten, die unbekannten (anonymen) Besuchern zugeordnet werden. |

![Tabelle der Top-Seitenansichten](./assets/web-engagement-dashboard-top-page-views.png){width="650" zoomable="yes"}

## [!UICONTROL Seitenansichten nach Kontoregion] {#page-views-by-region}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_page_views_by_region"
>title="Seitenansichten nach Kontoregion"
>abstract="Anzahl der Seitenansichten nach der geografischen Region der aktiv verknüpften Konten."

Diese Visualisierung zeigt die Anzahl der Seitenansichten nach Kontoregion für Ansichten mit einer aktiven Kontoverknüpfung an. Verwenden Sie sie, um die Web-Aktivität über Regionen hinweg zu vergleichen. Bewegen Sie den Mauszeiger über einen Balken im Diagramm, um die folgenden Details anzuzeigen:

* Name der Kontoregion
* Anzahl der Seitenansichten

![Seitenansichten nach Kontoregion](./assets/web-engagement-dashboard-page-views-by-account-region.png){width="500" zoomable="yes"}

## [!UICONTROL Seitenansichten nach Kontobranche] {#page-views-by-industry}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_page_views_by_industry"
>title="Seitenansichten nach Kontobranche"
>abstract="Anzahl der Seitenansichten nach der Branchenklassifizierung der aktiv verknüpften Konten."

Diese Visualisierung zeigt die Anzahl der Seitenansichten nach Kontoindustrie für Ansichten mit einer aktiven Kontoverknüpfung an. Verwenden Sie sie, um Web-Aktivitäten branchenübergreifend zu vergleichen. Bewegen Sie den Mauszeiger über einen Balken im Diagramm, um die folgenden Details anzuzeigen:

* Name der Kontoindustrie
* Anzahl der Seitenansichten

![Seitenansichten nach Kontobranche](./assets/web-engagement-dashboard-page-views-by-account-industry.png){width="500" zoomable="yes"}

## Interagieren mit den Daten {#engage-with-data}

Verwenden Sie _Mehr_ (**…**), um mit den Daten zu interagieren oben rechts in jedem Diagramm und wählen Sie **[!UICONTROL Mehr anzeigen]**, um erweiterte Daten und Einblicke anzuzeigen.

Das angezeigte Popup enthält ein Diagramm und eine Tabelle, die die Aufschlüsselung der Daten anzeigt.

Um die Daten herunterzuladen, klicken Sie oben rechts in der Datentabelle auf **[!UICONTROL CSV herunterladen]**.

![Tabelle der Top-Seitenansichten Popup „Mehr anzeigen“ - Klicken Sie auf „CSV herunterladen“](./assets/web-engagement-dashboard-top-page-views-view-more.png){width="700" zoomable="yes"}
