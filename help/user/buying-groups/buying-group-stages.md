---
title: Einkaufsgruppenetappen
description: Erstellen Sie benutzerdefinierte Einkaufsgruppen-Staging-Modelle mit Eintritts-, Erfolgs- und Fehlerphasen, um den Fortschritt und die Journey-Aktionen der Trigger-Konten in Journey Optimizer B2B Edition zu verfolgen.
feature: Buying Groups, Account Journeys
role: User
exl-id: 3067e51d-4cbe-47da-aed1-ec58496ca6d0
autotag-review: 2026-03-30T21:47:43.205Z
TQID: 'https://experienceleague.adobe.com/sacgNlKYTxgMkdbXTgqIDJIzhL68LcdUoWbd2-OFFUw'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: afadf741-c5fe-42cd-8013-23bb6ff2d1bc
    internal-label: Buying Groups
  - id: a4b836d9-ffdd-4df3-a62a-f78b830cf059
    internal-label: Journeys
subfeature_v2:
  - id: c31bc6c7-76bc-467b-80c0-7315a4e3f6be
    internal-label: Account Journeys
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: d9b663ab-b785-4c49-8fc3-d3dda520c908
    internal-label: Automated decisioning
source-git-commit: 77228c1dddcf4a22335b3c5725e996e40c61a9cd
workflow-type: tm+mt
source-wordcount: '2326'
ht-degree: 2%
---
# Käufergruppenphasen

Die Stadien der Einkaufsgruppen verfolgen den Fortschritt der Einkaufsgruppen bei der Konvertierung von Opportunities in Kunden. Verwenden Sie diese Funktion, um den Fortschritt der Einkaufsgruppe zu verfolgen und die nächsten besten Aktionen für Mitglieder der Einkaufsgruppe zu identifizieren.

Definieren Sie die Phasen innerhalb eines einzelnen Staging-Modells, indem Sie mehrere Phasen und den Übergangsfluss zwischen ihnen definieren. Eine oder mehrere Phasen sind für den Eintritt in den Lebenszyklus vorgesehen. Das Modell ermöglicht eine nichtlineare Progression, z. B. von Stufe A zu Stufe B, C oder D. Eine Stufe muss als Erfolgsstufe bezeichnet werden, z. B. ein Kauf oder ein unterzeichneter Vertrag. Optional kann eine weitere Stufe als Fehlerstufe eingestuft werden, z. B. ein abgelehnter Vertrag oder der Kauf einer konkurrierenden Lösung von einem anderen Anbieter. Überwachen Sie diese Phasen über [intelligente Dashboards](../dashboards/intelligent-dashboard.md), die zeigen, wie Einkaufsgruppen in Bezug auf den Abschluss einer Verkaufschance oder die Umwandlung einer Opportunity in einen Kunden vorankommen.

![Beispiel für den Kauf von Gruppenphasen](assets/buying-group-stages-lifecycle-diagram.png){width="800" zoomable="yes"}

![Video](../../assets/do-not-localize/icon-video.svg){width="30"} [Videoüberblick ansehen](#overview-video)

## Definieren des Modells für Einkaufsgruppenstufen

Sie erstellen und konfigurieren ein Einkaufsgruppenstufenmodell, indem Sie:

* Hinzufügen der Lebenszyklusphasen
* Transitionsflüsse definieren
* Bestimmung der Eingangs- und Zielstadien

Es wird nur ein Modell unterstützt. Um das optimale Modell zu planen, wenden Sie sich an Ihre Marketing- und Vertriebsteams, bevor Sie es in Journey Optimizer B2B Edition erstellen und veröffentlichen.<!-- Initially, only one stage model can be created, but future releases will support multiple stage models, allowing users to select which model to use in a journey. -->

Wenn Sie das Einkaufsgruppen-Staging-Modell erstellen, befindet es sich automatisch im Status _Entwurf_ und kann nicht gelöscht oder umbenannt werden. Er verbleibt in diesem Status, wenn Sie die Phasen definieren und den Übergangsfluss zwischen den Phasen konfigurieren. Wenn sich das Modell im Status Veröffentlicht (_Live_) befindet, kann es nicht geändert werden.

### Modell erstellen

1. Gehen Sie im linken Navigationsbereich zu **[!UICONTROL Konten]** > **[!UICONTROL Einkaufsgruppen]**.

1. Wählen Sie auf der Seite „Einkaufsgruppen“ die Registerkarte **[!UICONTROL Schritte]** aus.

   ![Registerkarte „Phasen“](assets/stages-tab-none.png){width="800" zoomable="yes"}

   Diese Registerkarte _[!UICONTROL Schritte]_ befindet sich in einem _leeren_ Status, bis Sie das Modell erstellen.

1. Klicken Sie in der Mitte der Seite auf **[!UICONTROL Modell erstellen]**.

1. Geben Sie im Dialogfeld den **[!UICONTROL Namen]** (erforderlich) und die **[!UICONTROL Beschreibung]** (optional) für das Modell ein.

   ![Namen und Beschreibung für das Modell hinzufügen](assets/stages-create-model-dialog.png){width="700" zoomable="yes"}

   Wenn Sie in diesem Dialogfeld auf _[!UICONTROL Abbrechen]_ klicken, kehren Sie zur Registerkarte _[!UICONTROL Schritte]_ in einem _leeren_ Status zurück.

1. Klicken Sie auf **[!UICONTROL Erstellen]**.

### Stadien definieren

Nachdem Sie das Modell erstellt haben, wird es im Arbeitsbereich geöffnet, und Sie werden aufgefordert, die Stadien für das Modell zu erstellen.

1. Klicken Sie auf **[!UICONTROL Stadien bearbeiten]**.

   ![Stadien zum leeren Modell hinzufügen](assets/stages-model-empty.png){width="700" zoomable="yes"}

1. Definieren Sie den ersten Schritt, indem Sie **[!UICONTROL Namen]** (erforderlich) und **[!UICONTROL Beschreibung]** (optional) eingeben.

   ![Namen und Beschreibung für das erste Stadium hinzufügen](assets/stages-model-stage-1.png){width="700" zoomable="yes"}

   Die Stadien müssen nicht in einer bestimmten Reihenfolge hinzugefügt werden, aber es bestimmt, wie die Stadien auf der Seite mit den Modelldetails aufgeführt werden. Beim Definieren der Übergangsregeln bestimmen Sie die Einstiegsphase und den Fluss zwischen den Phasen.

1. Klicken Sie auf **[!UICONTROL Schritt hinzufügen]** und wiederholen Sie Schritt 2, um einen weiteren Schritt zu definieren.

   Wiederholen Sie diesen Schritt, bis Sie die für das Modell erforderlichen Schritte festgelegt haben.

   ![Für das Modell definierte Stadien](assets/stages-model-stages-added.png){width="700" zoomable="yes"}

1. Wenn Sie mit den von Ihnen definierten Phasen zufrieden sind, klicken Sie auf **[!UICONTROL Speichern]**.

   >[!IMPORTANT]
   >
   >**Nach dem Speichern der Einkaufsgruppenphasen können diese nicht mehr entfernt werden.** Sie können jedoch den Namen und die Beschreibung für jede der Phasen ändern, solange das Modell im Status _Entwurf_ bleibt.

### Konfigurieren des Workflows und der Übergangsregeln

Nachdem Sie die Stadien gespeichert haben, kehren Sie zum Modellarbeitsbereich zurück. Die Spalte _[!UICONTROL Zulässige Übertragung nach]_ ist leer. Dies bedeutet, dass die Übergangsregeln für die Modellphasen noch nicht definiert sind.

![Übergangsregeln sind noch nicht definiert](assets/stages-model-stages-empty-rules.png){width="700" zoomable="yes"}

Übergangsregeln bestimmen, wie eine Einkaufsgruppe von einem Stadium zu einem anderen wechseln kann. Sie kann beispielsweise von einer Einstiegsphase in eine Mittelphase und von einer Mittelphase in verschiedene andere Phasen übergehen. Eine Einstiegsphase ist eine Anfangsphase, in die eine Einkaufsgruppe aus einem leeren Status eintreten kann. Zielphasen werden als Erfolgs- oder Fehlerphasen klassifiziert.

1. Klicken Sie oben rechts auf **[!UICONTROL Übergangsregeln bearbeiten]**.

   Diese Aktion öffnet das Dialogfeld _[!UICONTROL Stufenregeln bearbeiten]_, in dem Sie die Logik für den Fluss definieren.

   Wenn Sie die Optionen festlegen, gibt es einige integrierte Leitplanken und Messaging, mit denen Sie vermeiden können, dass im Fluss Logikfehler auftreten. Sie können auf _[!UICONTROL Abbrechen]_ klicken, um das Dialogfeld zu schließen und ohne Änderungen zur Registerkarte _[!UICONTROL Schritte]_ zurückzukehren.

1. Bestimmen Sie im Abschnitt _[!UICONTROL Select-Phase]_ die Anfangs- und Endphase des Flusses:

   * **[!UICONTROL Einstiegspunkt-Phase]** (erforderlich) - Bestimmen Sie eine oder mehrere Einstiegsphasen für die Einkaufsgruppen-Opportunity.

   * **[!UICONTROL Erfolgsstufe]** (erforderlich) - Bestimmt das Stadium, das anzeigt, dass die Kaufgruppenchance erfolgreich ist (Ziel).

   * **[!UICONTROL Fehlerphase]** (optional) - Bestimmen Sie eine oder mehrere Phasen, die anzeigen, dass die Kaufgruppen-Opportunity einen Fehlerpunkt (Ziel) erreicht hat.

   ![Konfigurieren der Einstiegspunktphasen und einer optionalen Fehlerphase](./assets/stages-model-edit-stage-rules.png){width="700" zoomable="yes"}

1. Definieren Sie für jede Nicht-Ziel-Phase eine oder mehrere Phasen, die im Fluss (Übergang) als Nächstes kommen.

   Für alle Nicht-Ziel-Stadien muss mindestens ein **[!UICONTROL Zulässiger Transit zu]** Stadium ausgewählt sein. Andernfalls ist die Modelllogik nicht gültig und Konten können in diesem Stadium bleiben, ohne dass ein Fortschritt zu Erfolg oder Misserfolg möglich ist.

   ![Übergänge zwischen Nicht-Ziel-Stadien konfigurieren](./assets/stages-model-edit-stage-rules-transitons.png){width="700" zoomable="yes"}

   Sie können optional eine Transition aus einer Fehlerphase angeben. Definieren Sie beispielsweise eine Phase mit dem Namen _Keine Antwort_ als Fehlerphase. Bestimmen Sie jedoch auch eine Phase mit dem Namen _Wiederaufnahme_ als möglichen Übergang, um Fälle zu identifizieren, in denen ein inaktives Konto reaktiviert wird.

1. Klicken Sie auf **[!UICONTROL Speichern]**.

   Mit der Rückkehr zur Seite mit Modelldetails werden die Phasen in einer Tabelle mit den zulässigen Transitionen sowie den Ziel- und Eingabeeigenschaften aufgeführt.

| Spalte | Beschreibung |
| ------ | ---------- |
| **[!UICONTROL Name des Stadiums]** | Name der Phase. Klicken Sie auf das Informationssymbol, um die Beschreibung für die Phase anzuzeigen. |
| **[!UICONTROL Transit zugelassen für]** | Listet die Stadien auf, die für eine _Aktion zum Verschieben nach_ im Modell gültig sind. |
| **[!UICONTROL Einstiegspunkt-Stadium]** | Gibt an, ob die Phase als Einstiegspunktphase gültig ist ([!UICONTROL Ja] oder [!UICONTROL Nein]). |
| **[!UICONTROL Ziel]** | Gibt an, ob die Phase als Zielphase ([!UICONTROL Erfolg] oder [!UICONTROL Fehler]) gekennzeichnet ist. |

![Für ein Entwurfsmodell definierte Stadien- und Übergangsregeln](assets/stages-model-draft-details.png){width="700" zoomable="yes"}

## Bearbeiten eines Entwurfsmodells

Solange das Modell der kaufenden Gruppenphasen in einem _Entwurfsstatus_ bleibt, können Sie die Stadien und Übergangsregeln bearbeiten.

_So zeigen Sie das Entwurfsmodell an :_

1. Gehen Sie im linken Navigationsbereich zu **[!UICONTROL Konten]** > **[!UICONTROL Einkaufsgruppen]**.

1. Wählen Sie auf der Seite _Einkaufsgruppen_ die Registerkarte **[!UICONTROL Phasen]** aus.

1. Klicken Sie auf den Modellnamen, um die Modelldetails zu öffnen.

### Stadien im Modell ändern

1. Klicken Sie auf **[!UICONTROL Stadien bearbeiten]**.

   Im Dialogfeld _[!UICONTROL Stadien bearbeiten]_ können Sie neue Stadien hinzufügen oder den Namen und die Beschreibung für vorhandene Stadien ändern.

   * Ändern Sie den **[!UICONTROL Namen]** oder die **[!UICONTROL Beschreibung]** eines beliebigen Schritts nach Bedarf.

   * Scrollen Sie nach unten und klicken Sie auf **[!UICONTROL Phase hinzufügen]**, um bei Bedarf eine neue Phase für das Modell zu definieren.

1. Wenn Sie mit den von Ihnen definierten Phasen zufrieden sind, klicken Sie auf **[!UICONTROL Speichern]**.

   Sie können auch auf _[!UICONTROL Abbrechen]_ klicken, um das Dialogfeld zu schließen und ohne Änderungen zur Modelldetailseite zurückzukehren.

### Übergangsregeln für das Modell bearbeiten

1. Klicken Sie auf **[!UICONTROL Übergangsregeln bearbeiten]**.

1. Ändern Sie im Dialogfeld _Stufenregeln bearbeiten_ die Flussoptionen nach Bedarf.

   Weitere Informationen zu diesen Optionen und deren Auswirkungen auf den Modellfluss finden Sie unter [Konfigurieren des Workflows und der Übergangsregeln](#configure-the-workflow-and-transition-rules).

1. Wenn Sie mit den definierten Übergangsregeln zufrieden sind, klicken Sie auf **[!UICONTROL Speichern]**.

   Sie können auch auf _[!UICONTROL Abbrechen]_ klicken, um das Dialogfeld zu schließen und ohne Änderungen zur Modelldetailseite zurückzukehren.

## Veröffentlichen des Modells für Einkaufsgruppenstufen

Wenn keine Validierungsfehler vorliegen, kann das Modell veröffentlicht werden. Nach der Veröffentlichung wechselt er in den Status _Live_ und kann verwendet werden, um den Kauf von Gruppenphasen in Account Journey voranzutreiben.

>[!IMPORTANT]
>
>**Nach der Veröffentlichung des Modells kann es nicht mehr aktualisiert oder gelöscht werden.** Vergewissern Sie sich vor dem Veröffentlichen des Modells, dass Sie die richtigen Daten haben.

1. Überprüfen Sie die definierten Stadien und Transitionen sorgfältig.

   Wenn Überarbeitungen erforderlich sind, bearbeiten Sie die Modellphasen.

1. Klicken Sie auf **[!UICONTROL Veröffentlichen]**.

1. Klicken Sie im Bestätigungsdialogfeld auf **[!UICONTROL Veröffentlichen]**.

   Mit der Rückkehr zur Seite mit Modelldetails wird das Modell als _[!UICONTROL Live]_ bezeichnet. Klicken Sie oben links auf den Pfeil _Zurück_, um zur Registerkarte _[!UICONTROL Schritte]_ zurückzukehren.

![Das veröffentlichte Modell](assets/stages-tab-model-live.png){width="700" zoomable="yes"}
<!--
 list these later when the Published columns are working correctly

Columns - Name, Status, Created by, Created date, Last updated by, Last update, Published by, Published on.
Name - Name of the stage model, hyperlinked. Clicking on it will navigate to the stage inventory page. 
Info icon beside the name - display the description on click.
Status - Live, Draft. If a draft stage model is Published, then its status is updated to Live. 
-->

## Löschen des Modells der Einkaufsgruppenstufen

Sie können das Modell der Käufergruppenschritte löschen, wenn es sich im Status „Entwurf“ oder „veröffentlicht“ befindet. Falls es veröffentlicht (live) ist, können Sie es nur löschen, wenn es nicht mit einem Lösungsinteresse verbunden ist.

1. Gehen Sie im linken Navigationsbereich zu **[!UICONTROL Konten]** > **[!UICONTROL Einkaufsgruppen]**.

1. Wählen Sie auf der Seite _Einkaufsgruppen_ die Registerkarte **[!UICONTROL Phasen]** aus.

1. Klicken Sie auf das Menüsymbol _Mehr_ (**…**) Wählen Sie neben dem Modellnamen der Stadien **[!UICONTROL Löschen]**.

   ![Modell für Gruppenphasen kaufen Mehr Menü](./assets/stages-model-list-more-menu.png){width="700"}

1. Klicken Sie im Dialogfeld zur Bestätigung auf **[!UICONTROL Löschen]**.

## Modell in Account-Journey verwenden

Wenn sich das Modell der Kaufphasen im Status _Live_ (veröffentlicht) befindet, fügen Sie das Modell zu den Lösungsinteressen hinzu, für die Sie es zur Verfolgung des Kaufgruppenfortschritts verwenden möchten. In Ihren Account-Journey können Sie Aktionen einbeziehen, um Accounts in ein bestimmtes Stadium zu überführen und Stadienübergänge als hinzuzufügen, die bestimmen, wie Accounts das Journey durchlaufen.

### Interessenverband der Lösung

Öffnen Sie für jedes vorhandene Lösungsinteresse, dem Sie das Modell der Einkaufsgruppenstufen zuordnen möchten, die Lösungsinteressendetails und fügen Sie das Modell hinzu. Sie können das Modell auch zu den Eigenschaften hinzufügen, wenn Sie [eine Interessenslösung erstellen](./solution-interests.md#create-a-solution-interest).

1. Select die Registerkarte _[!UICONTROL Lösungsinteresse]_.

1. Verwenden Sie eine der folgenden Methoden, um die Eigenschaften für die Projektmappe zu öffnen, die Sie bearbeiten möchten:

   * Klicken Sie auf den Namen des Lösungsinteresses.
   * Klicken Sie auf die Auslassungszeichen (**…**). daneben und wählen Sie **[!UICONTROL Bearbeiten]**.

   ![Menü „Weitere Informationen zur Lösung“](assets/solution-interests-more-menu.png){width="500" zoomable="no"}

1. Select das **[!UICONTROL Modell für den Gruppeneinkauf]**, um den Fortschritt für den Gruppeneinkauf zu verwenden (optional).

   ![Select: Das Stadienmodell der Einkaufsgruppen für die jeweilige Lösung](assets/solution-interest-edit-buying-group-stages-model.png){width="700" zoomable="yes"}

1. Ändern Sie bei Bedarf die Einstellung **[!UICONTROL Vorhandene Einkaufsgruppen aktualisieren]**.

   Wenn diese Option aktiviert ist, werden alle vorhandenen Einkaufsgruppen, die mit dem Lösungsinteresse gepaart sind, über den 24-stündigen Synchronisierungszyklus aktualisiert.

1. Klicken Sie auf **[!UICONTROL Speichern]**.

### Pfade aufteilen

Mit einem [geteilten Pfadknoten](../journeys/split-merge-paths-nodes.md#split-paths) können Sie nach Gruppen-Kaufphasen auf Konto- oder Personenebene filtern. Fügen Sie beispielsweise eine Einkaufsgruppenstufe als Pfadbedingung hinzu, wenn Sie Pfade durch ein gekauftes Gruppenmitglied aufteilen.

>[!BEGINTABS]

>[!TAB Kontoebene]

1. Öffnen Sie die Konto-Journey im Editor.

1. Klicken Sie auf das Pluszeichen ( **+** ) auf einem Pfad und wählen Sie **[!UICONTROL Pfade aufteilen]**.

   ![Journey-Knoten hinzufügen - Pfade aufteilen](../journeys/assets/add-node-split.png){width="300"}

1. Wählen Sie in den Knoteneigenschaften rechts **[!UICONTROL Konten]** für die Aufspaltung aus.

1. Um eine Bedingung zu definieren, die für _[!UICONTROL Pfad 1]_ gilt, klicken Sie auf **[!UICONTROL Bedingung anwenden]**.

   ![Pfadknoten aufteilen - Bedingung hinzufügen](../journeys/assets/node-split-properties-apply-condition.png){width="500"}

1. Um den Aufspaltungspfad zu definieren, fügen Sie den Filter Einkaufsgruppe im Bedingungseditor hinzu.

   * Erweitern Sie links unten die **[!UICONTROL Sonderfilter]** und ziehen Sie das Attribut **[!UICONTROL Hat Einkaufsgruppe]** in den Filterarbeitsbereich.

   * Legen Sie die **[!UICONTROL Interessenslösung]** auf einen Wert fest, der mit dem Kaufgruppen-Stadienmodell verknüpft ist.

   * Klicken Sie auf **[!UICONTROL Begrenzung hinzufügen]** und wählen Sie **[!UICONTROL Gruppenphase kaufen]**.

     ![Pfadknoten aufteilen - Bedingungsfilterlogik](./assets/stages-split-condition-buying-group-stage.png){width="700" zoomable="yes"}

   * Klicken Sie auf **[!UICONTROL Fertig]**.

   Der Aufspaltungspfad wird in den Knoteneigenschaften auf der rechten Seite definiert.

   ![Knoteneigenschaften von aufgeteilten Journey](./assets/stages-split-node-account-properties.png){width="600" zoomable="yes"}

1. Fahren Sie mit dem Definieren anderer Pfade für den Aufspaltungsknoten fort und speichern Sie die Journey.

>[!TAB Personenebene]

1. Öffnen Sie die Konto-Journey im Editor.

1. Klicken Sie auf das Pluszeichen ( **+** ) auf einem Pfad und wählen Sie **[!UICONTROL Pfade aufteilen]**.

   ![Journey-Knoten hinzufügen - Pfade aufteilen](../journeys/assets/add-node-split.png){width="300"}

1. Wählen Sie in den Knoteneigenschaften auf der rechten Seite **[!UICONTROL Personen]** für die Aufspaltung aus.

   Behalten Sie als Standard für das _[!UICONTROL Attribut, das für Bedingungen verwendet wird]_, nur **[!UICONTROL Personenattribute bei]**.

1. Um eine Bedingung zu definieren, die für _[!UICONTROL Pfad 1]_ gilt, klicken Sie auf **[!UICONTROL Bedingung anwenden]**.

   ![Pfadknoten aufteilen - Bedingung hinzufügen](../journeys/assets/node-split-properties-apply-condition.png){width="500"}

1. Um den Aufspaltungspfad zu definieren, fügen Sie den Filter Einkaufsgruppe im Bedingungseditor hinzu.

   * Erweitern Sie links unten die **[!UICONTROL Sonderfilter]** und ziehen Sie das Attribut **[!UICONTROL Mitglied der Einkaufsgruppe]** in den Filterarbeitsbereich.

   * Legen Sie die **[!UICONTROL Interessenslösung]** auf einen Wert fest, der mit dem Kaufgruppen-Stadienmodell verknüpft ist.

   * Klicken Sie auf **[!UICONTROL Begrenzung hinzufügen]** und wählen Sie **[!UICONTROL Gruppenphase kaufen]**.

     ![Pfadknoten aufteilen - Bedingungsfilterlogik](./assets/stages-split-condition-member-of-buying-group.png){width="700" zoomable="yes"}

   * Klicken Sie auf **[!UICONTROL Fertig]**.

   Der Aufspaltungspfad wird in den Knoteneigenschaften auf der rechten Seite definiert.

   ![Journey-Knoten - Überwachen von Ereignissen im Konto](./assets/stages-split-node-people-properties.png){width="600" zoomable="yes"}

1. Fahren Sie mit dem Definieren anderer Pfade für den Aufspaltungsknoten fort und speichern Sie die Journey.

>[!ENDTABS]

### Aktion für Einkaufsgruppen-Staging-Konto aktualisieren

Mithilfe eines [Kontoaktionsknotens](../journeys/action-nodes.md#add-an-account-based-action) können Sie das Kaufgruppenstadium aktualisieren. Die Definition dieses Knotens umfasst die Auswahl des Lösungsinteresses und die Definition der neuen Phase für die Einkaufsgruppe.

>[!NOTE]
>
>Wenn die neue Phase keine gültige Transition (wie im Modell definiert) ist, wird die Aktion nicht auf das Konto angewendet.

1. Öffnen Sie die Konto-Journey im Editor.

1. Klicken Sie auf das Pluszeichen ( **+** ) in einem Pfad und wählen Sie **[!UICONTROL Aktion durchführen]**.

   ![Journey-Knoten hinzufügen - Aktion durchführen](../journeys/assets/add-node-action.png){width="400"}

1. Wählen Sie rechts in den Knoteneigenschaften **[!UICONTROL Konten]** für die Aktion aus.

1. Um die Phase der Einkaufsgruppe zu aktualisieren, definieren Sie die Aktion.

   * Für **[!UICONTROL Aktion auf Konten]** wählen Sie **[!UICONTROL Einkaufsgruppenstufe aktualisieren]**.

   * Wählen Sie für **[!UICONTROL Interesse an Select-Lösungen]** eine Option aus, die mit dem Kaufgruppen-Staging-Modell verknüpft ist.

   * Wählen Sie für **[!UICONTROL Neues Stadium]** das Stadium aus, zu dem das Konto gewechselt werden soll.

   Die Aktion wird in den Knoteneigenschaften auf der rechten Seite definiert.

   ![Journey-Knoten - Aktion für ein Konto ausführen](./assets/stages-take-action-node-update-buying-group-stage.png){width="600" zoomable="yes"}

1. Nehmen Sie weitere Änderungen vor und speichern Sie die Journey.

### Kontoereignis

Verwenden Sie den Eintritt einer Kaufgruppen-Stadienänderung, um das Konto mit dem nächsten Schritt im Journey fortzufahren. Die Definition dieses Knotens umfasst die Auswahl des Lösungsinteresses und zusätzliche Einschränkungen, um den Ereignis-Trigger zu erfüllen.

1. Öffnen Sie die Konto-Journey im Editor.

1. Klicken Sie auf das Pluszeichen ( **+** ) in einem Pfad und wählen Sie **[!UICONTROL Auf ein Ereignis warten]**.

   ![Journey-Knoten hinzufügen - Ereignis überwachen](../journeys/assets/add-node-event.png){width="400"}

1. Wählen Sie in den Knoteneigenschaften rechts **[!UICONTROL Konten]** für den Ereignistyp aus.

1. Für das Ereignis **[!UICONTROL Select-Konten]** wählen Sie **[!UICONTROL Änderung in der Einkaufsgruppenphase]**.

1. Klicken Sie auf **[!UICONTROL Ereignis bearbeiten]** und definieren Sie Details für das Ereignis.

   * Für **[!UICONTROL Interesse an Lösung]** erfüllen Sie die Bedingung für ein Lösungsinteresse, das mit dem Modell für kaufende Gruppenstufen verknüpft ist.

   * Klicken Sie auf **[!UICONTROL Begrenzung hinzufügen]** und wählen Sie die Änderung der Einkaufsgruppenphase aus, die Sie für das Auslösen des Ereignisses verwenden möchten.

     ![Journey-Knoten - Überwachen von Ereignissen im Konto](./assets/stages-event-node-edit-buying-group-stage-change.png){width="700" zoomable="yes"}

   * Klicken Sie auf **[!UICONTROL Fertig]**.

   Das Ereignis wird in den Knoteneigenschaften auf der rechten Seite definiert.

   ![Journey-Knoten - Überwachen von Ereignissen im Konto](./assets/stages-event-node-stage-change-properties.png){width="700" zoomable="yes"}

1. Nehmen Sie weitere Änderungen vor und speichern Sie die Journey.

## Übersichtsvideo

>[!VIDEO](https://video.tv.adobe.com/v/3509253/?learn=on)
