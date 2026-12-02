---
title: Interaktionsübersicht-Dashboard
description: Erfahren Sie, wie im Dashboard „Interaktionsübersicht“ Aktivitäten und Filter die interaktiven und nicht interaktiven Zahlen für Konten, Einkaufsgruppen und Personen bestimmen.
feature: Dashboards, Engagement
role: User
exl-id: 46363ed8-755a-4368-b53c-0b3629b64934
autotag-review: 2026-03-30T22:44:41.871Z
TQID: 'https://experienceleague.adobe.com/kPDEmNYLphx3OIt8Q7LmK3Ofjsj9Gl8giNQ2aTh9H-0'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: afadf741-c5fe-42cd-8013-23bb6ff2d1bc
    internal-label: Buying Groups
  - id: f979fe0e-02fe-4599-b492-7b3df1d4e7dc
    internal-label: Intelligent Insights
  - id: 7da10825-0f0b-5df3-8450-465ae8d76951
    internal-label: Dashboards
subfeature_v2:
  - id: d5e018de-9479-48a8-96a8-176c73166631
    internal-label: Engagement
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
source-git-commit: 0bc88b797fe052d0e103d556c3dbacf1c651f558
workflow-type: tm+mt
source-wordcount: '693'
ht-degree: 5%
---
# Interaktionsübersicht-Dashboard

Verwenden Sie das Dashboard für die Interaktionsübersicht in [!DNL Adobe Journey Optimizer B2B Edition], um die Interaktion über Konten, Einkaufsgruppen und Personen hinweg zu überwachen. Ringdiagramme fassen den Interaktionsstatus zusammen, und Liniendiagramme zeigen Veränderungen im Zeitverlauf.

Um auf das _Interaktions-Dashboard_ zuzugreifen, wählen Sie das **[!UICONTROL Dashboard]**-Element in der linken Navigationsleiste aus. Wählen Sie dann die Registerkarte **[!UICONTROL Interaktion]** oben auf der Seite aus.

<!-- To generate a shareable PDF of your current view, click **[!UICONTROL Export]** at the top-right corner of the page. To engage with the data, use the action menu in the top-right corner. -->

![Interaktions-Dashboard](./assets/engagement-dashboard.png){width="800" zoomable="yes"}

## Dashboard-Populationsregeln {#dashboard-population}

Das Dashboard zählt verschiedene Konten, Einkaufsgruppen und Personen mit Aktivitäten, die mit dem ausgewählten Datumsbereich und den ausgewählten Attributfiltern übereinstimmen. Zählungen schließen gelöschte Datensätze aus und erfordern die entsprechenden aktiven Beziehungen.

Die übereinstimmenden Datensätze werden wie folgt klassifiziert:

* **[!UICONTROL Interagiert]**: Datensätze mit mindestens einer qualifizierten eingehenden Interaktionsaktivität im ausgewählten Berichtszeitraum.
* **[!UICONTROL Nicht interagiert]**: Datensätze mit übereinstimmender Aktivität, aber ohne qualifizierte eingehende Interaktionsaktivität in diesem Zeitraum.

Die Anzahl [!UICONTROL Nicht aktiviert] umfasst nicht alle inaktiven Datensätze in Ihrer Datenbank. Ein Datensatz muss über Aktivitäten verfügen, die mit dem ausgewählten Datumsbereich übereinstimmen, und Filter müssen in jeder Kategorie angezeigt werden.

Diese Klassifizierungen sind von den [Interaktionsbewertungen](../buying-groups/engagement-scores.md) getrennt, die gewichtete Aktivitäten und Rollen zur Berechnung numerischer Bewertungen verwenden. Das Dashboard verwendet während des Berichtszeitraums eine qualifizierte Aktivität, keine numerische Score-Schwelle.

Im Gegensatz zum [Dashboard für Web-Interaktionen](./web-engagement-dashboard.md), das Seitenansichten zählt, zählt dieses Dashboard verschiedene Datensätze mit übereinstimmender Aktivität. Die beiden Dashboards messen verschiedene Aspekte der Interaktion, sodass ihre Gesamtwerte nicht direkt vergleichbar sind.

## Interaktion nach Konten/Einkaufsgruppe/Personen {#engagement-accounts-buying-groups-people}

In den Kreisdiagrammen werden übereinstimmende Konten, Einkaufsgruppen oder Personen in [!UICONTROL Interaktiv] und [!UICONTROL Nicht interagiert] Kategorien unterteilt. Die zentrale Abbildung zeigt die Gesamtzahl der übereinstimmenden Datensätze für dieses Diagramm an.

![Interaktion nach Konten und Personen](assets/engagement-accounts.png){width="500"}

## Konten/Einkaufsgruppen/im Zeitverlauf engagierte Personen {#engagement-over-time}

Diese Liniendiagramme zeigen die Anzahl der übereinstimmenden Konten, Einkaufsgruppen oder Personen im Zeitverlauf an. Separate Zeilen zeigen [!UICONTROL Interagierte] und [!UICONTROL Nicht interagierende] Datensätze. Bewegen Sie den Mauszeiger über eine Zeile, um die Anzahl für ein bestimmtes Datum anzuzeigen.

![Interaktion von Konten und Personen im Zeitverlauf](assets/engagement-accounts-over-time.png){width="500"}

## Filtern der Daten {#filter-data}

Sie können die angezeigten Daten nach Datumsbereich und Attributen filtern.

### Filter für Datumsbereich {#date-range-filter}

Verwenden Sie den Filter _[!UICONTROL Datumsbereich]_ oben rechts, um die Daten nach dem Datumsbereich zu filtern.

![Die angezeigten Daten nach Datumsbereich filtern](./assets/engagement-date-filter.png){width="380"}

Klicken Sie für den Bereich **[!UICONTROL Benutzerdefiniert]** auf das Symbol _Kalender_ (![Kalendersymbol](../assets/do-not-localize/icon-calendar.svg) ), um ein Start- und Enddatum anzugeben. Das Enddatum wird standardmäßig auf den aktuellen Tag festgelegt.

![Die angezeigten Daten nach Attributen filtern](./assets/engagement-date-filter-custom.png){width="380"}

### Attributfilter {#attribute-filter}

Klicken Sie oben links auf das Symbol _Filter_ ( ![Filtersymbol](../assets/do-not-localize/icon-filter.svg) ), um die angezeigten Daten mit einem der folgenden Attribute zu filtern:

* Lösungsinteresse
* Interaktionstyp
* Region
* Branche
* Rolle des Käufergruppenmitglieds

![Die angezeigten Daten nach Attributen filtern](./assets/engagement-dashboard-filters.png){width="500"}

Select gibt für jedes Attribut so viele Werte an, wie Sie zum Filtern der Daten verwenden möchten, und klickt auf **[!UICONTROL Anwenden]**.

## Interagieren mit den Daten {#engage-with-data}

Um mit den Daten zu interagieren, verwenden Sie das Menü _Mehr_ ( **…** ) oben rechts in jedem Diagramm.

![Daten des Interaktions-Dashboards - Aktionsmenü](assets/engagement-action-menu.png){width="300"}

### Drill-Through {#drill-through}

Wählen Sie für ein Kreisdiagramm **[!UICONTROL Drill-Through]** für eine detaillierte Analyse der Daten zu einzelnen Gruppeninteraktionen.

Die auf das Dashboard angewendeten globalen Filter (Datumsbereich und Attribute) werden übernommen. Klicken Sie oben links auf das Symbol _Filter_ ( ![Filtersymbol](../assets/do-not-localize/icon-filter.svg) ), um die Attributfilter[&#128279;](#filter-data) für die Drill-Through-Ansicht zu ändern. [Verwenden Sie die Datumsbereichsauswahl oben rechts, um den Datumsbereich](#date-range-filter) für die Drill-Through-Ansicht zu ändern.

![Drill-Through für den Zugriff auf Diagrammdaten](./assets/engagement-buying-groups-drill-through.png){width="700" zoomable="yes"}

| Interaktion nach Konten | Interaktion nach Käufergruppen | Interaktion nach Personen |
| ---------------------- | --------------------------- | -------------------- |
| <li>Kontoname <li>Status <li>Interaktive Personen (Zahl)<li>Interaktionsaktivitäten (Zahl) <li>Letzte Interaktion (Datum) | <li>Käufergruppe <li>Konto <li>Lösungsinteresse <li>Status <li>Interaktionsaktivitäten (Zahl) | <li>Name <li>Status <li>E-Mail (Adresse) <li>Interaktionsaktivitäten (Zahl) <li>Letzte Interaktion (Datum) |

Sie können oben rechts auf das Menüsymbol _Mehr_ ( **..** ) klicken und **[!UICONTROL Mehr anzeigen]** wählen, um [erweiterte Daten und Einblicke anzuzeigen](#view-more).

### Mehr anzeigen {#view-more}

Wählen Sie **[!UICONTROL Mehr anzeigen]** für erweiterte Daten und Einblicke.

![Interaktion nach Konten und Personen](./assets/engagement-buying-groups-time-view-more.png){width="700" zoomable="yes"}

Abhängig vom Diagramm gibt es erweiterte Daten für Folgendes:

| Interaktion nach Konten/Einkaufsgruppen/Personen | Konten/Einkaufsgruppen/im Zeitverlauf engagierte Personen |
| ----------------------------------------------- | -------------------------------------------------- |
| <li>Eingebunden <li>Nicht eingestellt | <li>Datum <li>Konten / Einkaufsgruppen / Personen (Zahl) <li>Eingebunden/Nicht eingebunden |

Um die erweiterten Daten zu kopieren, klicken Sie oben rechts auf **[!UICONTROL CSV herunterladen]**.
