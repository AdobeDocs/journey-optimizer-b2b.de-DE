---
title: Select Experience-Ereignisse und -Felder
description: Select Experience Platform-Ereignisse und -Felder für die Echtzeit-Entscheidungsfindung von Triggern in Journey basierend auf dem Kundenverhalten.
feature: Setup, Integrations
role: Admin
solution: Journey Optimizer B2B Edition, Experience Platform
exl-id: a7696d03-f4c4-4f64-8ef2-b15e59b59770
autotag-review: 2026-03-27T22:58:08.848Z
TQID: 'https://experienceleague.adobe.com/vmRXmmc19LjpJf6EQ0BipW8oXn5GdKT3r-boHLd-XmQ'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
  - id: edbd1a0e-46c8-49da-8c10-dba9ec80bba9
    internal-label: Experience Platform
feature_v2:
  - id: c8f3fb27-3167-48ac-a66a-fa4bc3f58dda
    internal-label: Integrations
  - id: d6e625c1-468f-4d73-9f32-fd1edb87f96b
    internal-label: Administration
subfeature_v2:
  - id: f6df9def-cdf7-4728-9ec8-3f65716828c7
    internal-label: Setup
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1d739148fbf05e510451628fe49892c016211d1b
workflow-type: tm+mt
source-wordcount: '1650'
ht-degree: 13%
---
# Select Experience-Ereignisse und -Felder

Admins können bestimmte Adobe Experience Platform (AEP) [Erlebnisereignisse](https://experienceleague.adobe.com/de/docs/experience-platform/xdm/classes/experienceevent){target="_blank"} und die zugehörigen Felder im Vereinigungsschema für Erlebnisereignisse auswählen. Nach der Auswahl können Benutzende Entscheidungsregeln konfigurieren, die auf diese Erlebnisereignisse lauschen, um dynamische und zielgerichtete Kampagnenaktionen zu ermöglichen, die auf nahezu in Echtzeit erfassten Ereignisdaten basieren.

![Video](../../assets/do-not-localize/icon-video.svg){width="30"} [Videoüberblick ansehen](#overview-video)
>[!PREREQUISITES]
>
>Für die Verwendung von Erlebnisereignissen und -feldern in Journey Optimizer B2B Edition sind profilaktivierte Erlebnisereignisschemata erforderlich. Weitere Informationen finden Sie unter [Echtzeit-Kundenprofile aktivieren](https://experienceleague.adobe.com/de/docs/platform-learn/getting-started-for-data-architects-and-data-engineers/enable-profiles){target="_blank"} in den Experience Platform-Tutorials.

Die Verwendung von AEP Experience Events in Journey erfolgt in zwei Schritten:

1. Ein Administrator [fügt den Journey Optimizer B2B Edition-Konfigurationen AEP-Erlebnisereignisse und -felder](#add-an-event) hinzu.

1. In einem Journey verwendet ein Marketer die konfigurierten Ereignisse auf eine dieser zwei Arten:

   * Fügt einen _Ereignisüberwachungsknoten_ hinzu und [wählt ein Erlebnisereignis](../journeys/listen-for-event-nodes.md#experience-events-account-people) zum Trigger-Journey-Fortschritt auf der Grundlage der Echtzeit-Ereignisaktivität während des Journey aus.
   * Fügt einen Knoten _Pfade nach Personen_ aufteilen und konfiguriert einen Pfad zum [Filtern eines Ereignisses](../journeys/split-merge-paths-nodes.md#experience-event-history-filtering) aus dem Ordner **[!UICONTROL Ereignisverlauf]**.

>[!BEGINSHADEBOX]

## Richtlinien und Einschränkungen {#guidelines-and-limitations}

Beachten Sie bei der Auswahl von Ereignissen zur Erreichung Ihrer Unternehmensziele Folgendes:

* Sie können bis zu 50 Ereignisse und bis zu 100 Felder pro Ereignis auswählen.

* Journey können Erlebnisereignisse überwachen, die über Experience Platform-Streaming-Funktionen aufgenommen werden, z. B. Web-SDK oder HTTP-API.

* Historische Erlebnisereignisdaten werden für eine Person gesammelt, wenn das Ereignis in der Journey Optimizer B2B Edition-Datenbank vorhanden ist. Für Personen, die bereits vorhanden sind, wenn ein Ereignistyp zum ersten Mal konfiguriert wird, beginnt die Aufstockung zum Zeitpunkt der Konfiguration. Bei neuen Personen beginnt die Akkumulation, wenn die Person zum ersten Mal hinzugefügt wird (ihre Vorgeschichte ist nicht rückwirkend verfügbar).

* Es gibt derzeit keinen Löschmechanismus für den akkumulierten Ereignisverlauf. Die Richtlinie zur langfristigen Aufbewahrung kann sich ändern.

* Wenn Sie ein Erlebnisereignis verwenden und die Journey veröffentlichen, können Sie weitere Felder hinzufügen, zuvor ausgewählte Felder jedoch nicht entfernen.

* Sie können ein Erlebnisereignis in mehreren Journey referenzieren oder es mehrmals auf derselben Journey verwenden.

>[!NOTE]
>
>Bei der Auswahl von XDM-Feldern für _[!UICONTROL Standard]_, _[!UICONTROL Relational]_ oder _[!UICONTROL Ereignisse]_ werden nur skalare Datentypen unterstützt. Arrays, Zuordnungen und Objekte sind nicht zulässig. Informationen zu den unterstützten Datentypen und ihren Wertbeschränkungen finden Sie unter [Unterstützte Feldtypen und Beschränkungen](./xdm-field-management.md#field-types-limits).

>[!ENDSHADEBOX]

## Verwalten von Erlebnisereignissen {#manage-experience-events}

1. Wählen Sie im linken Navigationsbereich **[!UICONTROL Administration]** > **[!UICONTROL Konfigurationen]**.

1. Klicken Sie im Zwischenbereich auf **[!UICONTROL XDM-Konfigurationen]** und anschließend auf die Registerkarte **[!UICONTROL Ereignisse]**, um die Liste der verfügbaren Ereignisse anzuzeigen.

   ![Auf die ausgewählten Erlebnisereignisse zugreifen](./assets/configurations-xdm-classes-events.png){width="800" zoomable="yes"}

   Die Liste wird gemäß der Spalte _[!UICONTROL Letzte Aktualisierung]_ angezeigt, wobei die zuletzt aktualisierten Ereignisse standardmäßig oben stehen.

   Auf dieser Seite können Sie [Ereignisse](#add-an-event) und [bearbeiten](#edit-an-event) zur Verwendung in Journey auswählen.

   Um auf die Details für ein ausgewähltes Ereignis zuzugreifen, klicken Sie auf den Ereignisnamen.

### Filtern der Ereignisliste {#filter-the-event-list}

Geben Sie Text in das Feld _[!UICONTROL Suchen]_ ein, um die angezeigten Ereignisse nach einer Übereinstimmung mit dem Ereignisnamen zu filtern.

![Liste der ausgewählten Ereignisse nach Namen filtern](./assets/configurations-xdm-classes-events-search.png){width="600" zoomable="yes"}

### Ereignis hinzufügen {#add-an-event}

Um ein Erlebnisereignis für einen _Ereignisknoten abfragen_ auf einer Journey verfügbar zu machen, wählen Sie das Ereignis und die unterstützten Felder aus.

1. Klicken Sie oben rechts auf **[!UICONTROL Select-Erlebnisereignis]**.

   Die Seite mit den Ereignisdetails wird angezeigt. Auf dieser Seite können Sie den Ereignistyp und die Felder auswählen.

   ![Ereignisdetails für ein neues Ereignis](./assets/configurations-xdm-classes-events-select-new.png){width="700" zoomable="yes"}

1. Wählen Sie den Ereignistyp.

   * Klicken Sie auf **[!UICONTROL Select-Ereignistyp]**.

   * Wählen Sie im Dialogfeld den Ereignistyp aus.

     Filtern Sie _[!UICONTROL angezeigte Liste mithilfe]_ Felds „Suche“ nach Namen. Mit dem Schieberegler **[!UICONTROL Nur ausgewählte Felder anzeigen]** können Sie die aktuellen Auswahlen überprüfen.

     ![Dialog &quot;Select-Ereignistyp“](./assets/configurations-xdm-classes-select-event-type-dialog.png){width="450" zoomable="yes"}

   * Klicken Sie auf **[!UICONTROL Auswählen]**.

1. Wählen Sie ein oder mehrere Felder für den Ereignistyp aus.

   * Klicken Sie auf **[!UICONTROL Select-Felder]**.

   * Wählen Sie im Dialogfeld die Felder aus, die Sie als Einschränkungen für übereinstimmende Ereignisse verwenden möchten.

     Filtern Sie _[!UICONTROL angezeigte Liste mithilfe]_ Felds „Suche“ nach Namen. Mit dem Schieberegler **[!UICONTROL Nur ausgewählte Felder anzeigen]** können Sie die aktuellen Auswahlen überprüfen.

     Dialogfeld ![Select-Felder](./assets/configurations-xdm-classes-select-fields-dialog.png){width="450" zoomable="yes"}

   * Klicken Sie auf **[!UICONTROL Auswählen]**.

1. Klicken Sie auf der Seite mit den Ereignisdetails auf **[!UICONTROL Speichern]**.

Die Liste auf der Registerkarte _[!UICONTROL Ereignisse]_ zeigt das gespeicherte Ereignis an.

### Ereignis bearbeiten {#edit-an-event}

Um die Felder zu ändern, bearbeiten Sie die Ereignisdetails.

1. Klicken Sie auf den Ereignisnamen oder auf das Symbol _Mehr Menü_ ( **…** ) und wählen Sie **[!UICONTROL Bearbeiten]**.

   ![Auf das Menüsymbol „Mehr“ klicken](./assets/configurations-xdm-classes-events-more-menu.png){width="500" zoomable="yes"}

1. Klicken Sie auf **[!UICONTROL Felder bearbeiten]**, um das Dialogfeld _[!UICONTROL Select-Felder]_ zu öffnen und weitere Felder hinzuzufügen.

   Sie können zuvor ausgewählte Felder nicht entfernen, nachdem eine Journey, die dieses Ereignis verwendet, veröffentlicht wurde.

1. Klicken Sie auf **[!UICONTROL Select]**, um Ihre Auswahl zu speichern.

### Ereignis entfernen {#remove-an-event}

Um zu verhindern, dass ein Erlebnisereignis in einem _Ereignisknoten_ innerhalb eines Journey verwendet wird, entfernen Sie das Ereignis. Sie können ein Ereignis nicht entfernen, wenn es von einer Journey mit dem Status _Geplant_, _Live_ oder _Beendet_ verwendet wird.

1. Klicken Sie auf das Symbol _Mehr Menü_ ( **..** ) neben dem Ereignisnamen und wählen Sie **[!UICONTROL Entfernen]**.

1. Klicken Sie im Bestätigungsdialogfeld auf **[!UICONTROL Entfernen]**.

   ![Entfernen des Ereignisses bestätigen](./assets/configurations-xdm-events-remove.png){width="500" zoomable="yes"}

## Ereignisse und Felder {#events-and-fields}

Für [!DNL Journey Optimizer B2B Edition] werden bestimmte Aktivitäten auf Personenebene als [!DNL Experience Platform] Erlebnisereignisse erfasst. Diese Ereignisse werden in einem Systemdatensatz gespeichert, der das XDM-Erlebnisereignisschema verwendet und Journey-spezifische Feldergruppen enthält. Sie können diese Ereignisse in [!UICONTROL Journey Optimizer B2B Edition] wie jedes andere Erlebnisereignis verwenden.

Jedes Ereignis zeigt einen definierten Satz von Feldern, die beim Journey verwendet werden können. _Auf ein Ereignis warten_ Knoten (ereignisbasierte Entscheidungsfindung). Um zu bestimmen, welches Ereignis und welche Felder in diesen Journey-Knoten verwendet werden sollen, überprüfen Sie die verfügbaren Ereignistypen und ihre Felder:

### E-Mail gesendet {#email-sent}

Dieses Ereignis verfolgt, wann eine Marketing-E-Mail an eine Person gesendet wurde.

Ereignistyp: `directMarketing.emailSent`

+++Felder

| Anzeigename | Path |
| ------------ | ---- |
| Kennung | `_id` |
| Ereignistyp | `eventType` |
| Zeitstempel | `timestamp` |
| Personen-ID | `personID` |
| Personen-Quell-ID | `personKey.sourceID` |
| Quelltyp der Person | `personKey.sourceType` |
| ID der Quellinstanz der Person | `personKey.sourceInstanceID` |
| Ursprungsschlüssel der Person | `personKey.sourceKey` |
| E-Mail-Quell-ID | `directMarketing.emailSent.mailingKey.sourceID` |
| E-Mail-Quelltyp | `directMarketing.emailSent.mailingKey.sourceType` |
| E-Mail-Quellinstanz-ID | `directMarketing.emailSent.mailingKey.sourceInstanceID` |
| E-Mail-Quellschlüssel | `directMarketing.emailSent.mailingKey.sourceKey` |
| Mailing-Name | `directMarketing.emailSent.mailingName` |
| Journey-ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| Knoten-ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### E-Mail übermittelt {#email-delivered}

Dieses Ereignis verfolgt, wann eine E-Mail erfolgreich an den E-Mail-Service einer Person zugestellt wurde.

Ereignistyp: `directMarketing.emailDelivered`

+++Felder

| Anzeigename | Path |
| ------------ | ---- |
| Kennung | `_id` |
| Ereignistyp | `eventType` |
| Zeitstempel | `timestamp` |
| Personen-ID | `personID` |
| Personen-Quell-ID | `personKey.sourceID` |
| Quelltyp der Person | `personKey.sourceType` |
| ID der Quellinstanz der Person | `personKey.sourceInstanceID` |
| Ursprungsschlüssel der Person | `personKey.sourceKey` |
| Mailingquellen-ID | `directMarketing.mailingKey.sourceID` |
| Quelltyp der E-Mail | `directMarketing.mailingKey.sourceType` |
| Quellinstanz-ID wird gesendet | `directMarketing.mailingKey.sourceInstanceID` |
| Quellschlüssel der E-Mail-Adresse | `directMarketing.mailingKey.sourceKey` |
| Mailing-Name | `directMarketing.mailingName` |
| Journey-ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| Knoten-ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### E-Mail geöffnet {#email-opened}

Dieses Ereignis verfolgt, wann eine Person eine Marketing-E-Mail geöffnet hat.

Ereignistyp: `directMarketing.emailOpened`

+++Felder

| Anzeigename | Path |
| ------------ | ---- |
| Kennung | `_id` |
| Ereignistyp | `eventType` |
| Zeitstempel | `timestamp` |
| Personen-ID | `personID` |
| Personen-Quell-ID | `personKey.sourceID` |
| Quelltyp der Person | `personKey.sourceType` |
| ID der Quellinstanz der Person | `personKey.sourceInstanceID` |
| Ursprungsschlüssel der Person | `personKey.sourceKey` |
| Mailingquellen-ID | `directMarketing.mailingKey.sourceID` |
| Quelltyp der E-Mail | `directMarketing.mailingKey.sourceType` |
| Quellinstanz-ID wird gesendet | `directMarketing.mailingKey.sourceInstanceID` |
| Quellschlüssel der E-Mail-Adresse | `directMarketing.mailingKey.sourceKey` |
| Mailing-Name | `directMarketing.mailingName` |
| Ist ein mobiles Gerät | `device.isMobileDevice` |
| Gerätemodell | `device.model` |
| Benutzeragent | `environment.browserDetails.userAgent` |
| Betriebssystem | `environment.operatingSystem` |
| Journey-ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| Knoten-ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### E-Mail angeklickt {#email-clicked}

Dieses Ereignis verfolgt, wann eine Person auf einen Link in einer Marketing-E-Mail geklickt hat.

Ereignistyp: `directMarketing.emailClicked`

+++Felder

| Anzeigename | Path |
| ------------ | ---- |
| Kennung | `_id` |
| Ereignistyp | `eventType` |
| Zeitstempel | `timestamp` |
| Personen-ID | `personID` |
| Personen-Quell-ID | `personKey.sourceID` |
| Quelltyp der Person | `personKey.sourceType` |
| ID der Quellinstanz der Person | `personKey.sourceInstanceID` |
| Ursprungsschlüssel der Person | `personKey.sourceKey` |
| Mailingquellen-ID | `directMarketing.mailingKey.sourceID` |
| Quelltyp der E-Mail | `directMarketing.mailingKey.sourceType` |
| Quellinstanz-ID wird gesendet | `directMarketing.mailingKey.sourceInstanceID` |
| Quellschlüssel der E-Mail-Adresse | `directMarketing.mailingKey.sourceKey` |
| Mailing-Name | `directMarketing.mailingName` |
| Link-URL | `directMarketing.linkURL` |
| Ist ein mobiles Gerät | `device.isMobileDevice` |
| Modell | `device.model` |
| Benutzeragent | `environment.browserDetails.userAgent` |
| Betriebssystem | `environment.operatingSystem` |
| Journey-ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| Knoten-ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### E-Mail aufgrund eines Bounce-Ereignisses unzustellbar {#email-bounced}

Dieses Ereignis verfolgt, wann eine E-Mail an eine Person gebounct hat.

Ereignistyp: `directMarketing.emailBounced`

+++Felder

| Anzeigename | Path |
| ------------ | ---- |
| Kennung | `_id` |
| Ereignistyp | `eventType` |
| Zeitstempel | `timestamp` |
| Personen-ID | `personID` |
| Personen-Quell-ID | `personKey.sourceID` |
| Quelltyp der Person | `personKey.sourceType` |
| ID der Quellinstanz der Person | `personKey.sourceInstanceID` |
| Ursprungsschlüssel der Person | `personKey.sourceKey` |
| Mailingquellen-ID | `directMarketing.mailingKey.sourceID` |
| Quelltyp der E-Mail | `directMarketing.mailingKey.sourceType` |
| Quellinstanz-ID wird gesendet | `directMarketing.mailingKey.sourceInstanceID` |
| Quellschlüssel der E-Mail-Adresse | `directMarketing.mailingKey.sourceKey` |
| Mailing-Name | `directMarketing.mailingName` |
| E-Mail | `directMarketing.email` |
| E-Mail-Bounce-Code | `directMarketing.emailBouncedCode` |
| E-Mail-Bounce-Details | `directMarketing.emailBouncedDetails` |
| Journey-ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| Knoten-ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### E-Mail nicht zugestellt (Soft Bounce) {#email-bounced-soft}

Dieses Ereignis verfolgt, wann eine E-Mail an eine Person Softbounce erzeugt.

Ereignistyp: `directMarketing.emailBouncedSoft`

+++Felder

| Anzeigename | Path |
| ------------ | ---- |
| Kennung | `_id` |
| Ereignistyp | `eventType` |
| Zeitstempel | `timestamp` |
| Personen-ID | `personID` |
| Personen-Quell-ID | `personKey.sourceID` |
| Quelltyp der Person | `personKey.sourceType` |
| ID der Quellinstanz der Person | `personKey.sourceInstanceID` |
| Ursprungsschlüssel der Person | `personKey.sourceKey` |
| Mailingquellen-ID | `directMarketing.mailingKey.sourceID` |
| Quelltyp der E-Mail | `directMarketing.mailingKey.sourceType` |
| Quellinstanz-ID wird gesendet | `directMarketing.mailingKey.sourceInstanceID` |
| Quellschlüssel der E-Mail-Adresse | `directMarketing.mailingKey.sourceKey` |
| Mailing-Name | `directMarketing.mailingName` |
| E-Mail | `directMarketing.email` |
| E-Mail-Bounce-Code | `directMarketing.emailBouncedCode` |
| E-Mail-Bounce-Details | `directMarketing.emailBouncedDetails` |
| Journey-ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| Knoten-ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### E-Mail abbestellt {#email-unsubscribed}

Dieses Ereignis verfolgt, wann eine Person sich von einer Marketing-E-Mail abgemeldet hat.

Ereignistyp: `directMarketing.emailUnsubscribed`

+++Felder

| Anzeigename | Path |
| ------------ | ---- |
| Kennung | `_id` |
| Ereignistyp | `eventType` |
| Zeitstempel | `timestamp` |
| Personen-ID | `personID` |
| Personen-Quell-ID | `personKey.sourceID` |
| Quelltyp der Person | `personKey.sourceType` |
| ID der Quellinstanz der Person | `personKey.sourceInstanceID` |
| Ursprungsschlüssel der Person | `personKey.sourceKey` |
| Mailingquellen-ID | `directMarketing.mailingKey.sourceID` |
| Quelltyp der E-Mail | `directMarketing.mailingKey.sourceType` |
| Quellinstanz-ID wird gesendet | `directMarketing.mailingKey.sourceInstanceID` |
| Quellschlüssel der E-Mail-Adresse | `directMarketing.mailingKey.sourceKey` |
| Mailing-Name | `directMarketing.mailingName` |
| Journey-ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| Knoten-ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### Seitenbesuch {#visit-web-page}

Dieser Ereignistyp ist die Standardmethode zum Markieren des Treffers als Seitenansicht.

Ereignistyp: `web.webpagedetails.pageViews`

+++Felder

| Anzeigename | Path |
| ------------ | ---- |
| Kennung | `_id` |
| Ereignistyp | `eventType` |
| Zeitstempel | `timestamp` |
| Personen-ID | `personID` |
| Personen-Quell-ID | `personKey.sourceID` |
| Quelltyp der Person | `personKey.sourceType` |
| ID der Quellinstanz der Person | `personKey.sourceInstanceID` |
| Ursprungsschlüssel der Person | `personKey.sourceKey` |
| Quellkennung der Webseite | `web.webPageDetails.webPageKey.sourceID` |
| Quelltyp der Web-Seite | `web.webPageDetails.webPageKey.sourceType` |
| Quellinstanz-ID der Web-Seite | `web.webPageDetails.webPageKey.sourceInstanceID` |
| Quellschlüssel der Webseite | `web.webPageDetails.webPageKey.sourceKey` |
| Name der Web-Seite | `web.webPageDetails.name` |
| Web-Seiten-URL | `web.webPageDetails.URL` |
| Web-Seiten-Abfrageparameter | `web.webPageDetails.queryParameters` |
| Webseiten-ID | `web.webPageDetails.webPageID` |
| Benutzeragent | `environment.browserDetails.userAgent` |
| Referrer-URL | `web.webReferrer.URL` |

+++

### Formular ausgefüllt {#form-filled-out}

Dieses Ereignis verfolgt, wann eine Person ein Formular auf einer Web-Seite ausgefüllt hat.

Ereignistyp: `web.formFilledOut`

+++Felder

| Anzeigename | Path |
| ------------ | ---- |
| Kennung | `_id` |
| Ereignistyp | `eventType` |
| Zeitstempel | `timestamp` |
| Personen-ID | `personID` |
| Personen-Quell-ID | `personKey.sourceID` |
| Quelltyp der Person | `personKey.sourceType` |
| ID der Quellinstanz der Person | `personKey.sourceInstanceID` |
| Ursprungsschlüssel der Person | `personKey.sourceKey` |
| Quellkennung des Webformulars | `web.fillOutForm.webFormKey.sourceID` |
| Quelltyp des Web-Formulars | `web.fillOutForm.webFormKey.sourceType` |
| Quellinstanz-ID des Web-Formulars | `web.fillOutForm.webFormKey.sourceInstanceID` |
| Quellschlüssel des Web-Formulars | `web.fillOutForm.webFormKey.sourceKey` |
| Web-Formular-ID | `web.fillOutForm.webFormID` |
| Name des Web-Formulars | `web.fillOutForm.webFormName` |
| Web-Seiten-Abfrageparameter | `web.webPageDetails.queryParameters` |
| Webseiten-ID | `web.webPageDetails.webPageID` |
| Benutzeragent | `environment.browserDetails.userAgent` |
| Referrer-URL | `web.webReferrer.URL` |

+++

### Weblink angeklickt {#web-link-clicked}

Das Ereignis signalisiert, dass die Web-SDK automatisch einen Link-Klick aufgezeichnet hat.

Ereignistyp: `web.webinteraction.linkClicks`

+++Felder

| Anzeigename | Path |
| ------------ | ---- |
| Kennung | `_id` |
| Ereignistyp | `eventType` |
| Zeitstempel | `timestamp` |
| Personen-ID | `personID` |
| Personen-Quell-ID | `personKey.sourceID` |
| Quelltyp der Person | `personKey.sourceType` |
| ID der Quellinstanz der Person | `personKey.sourceInstanceID` |
| Ursprungsschlüssel der Person | `personKey.sourceKey` |
| Quell-ID der Web-Interaktion | `web.webInteraction.webInteractionKey.sourceID` |
| Quelltyp für Web-Interaktion | `web.webInteraction.webInteractionKey.sourceType` |
| Quellinstanz-ID für Web-Interaktion | `web.webInteraction.webInteractionKey.sourceInstanceID` |
| Quellschlüssel der Web-Interaktion | `web.webInteraction.webInteractionKey.sourceKey` |
| Webinteraktions-Link-ID | `web.webInteraction.linkID` |
| Web Interaction Link URL | `web.webInteraction.linkURL` |
| Web-Seiten-Abfrageparameter | `web.webPageDetails.queryParameters` |
| Webseiten-ID | `web.webPageDetails.webPageID` |
| Benutzeragent | `environment.browserDetails.userAgent` |
| Referrer-URL | `web.webReferrer.URL` |

+++

### Interessanter Moment {#interesting-moment}

Dieses Ereignis verfolgt, wann ein interessanter Moment für eine Person aufgezeichnet wurde.

Ereignistyp: `leadOperation.interestingMoment`

+++Felder

| Anzeigename | Path |
| ------------ | ---- |
| Kennung | `_id` |
| Ereignistyp | `eventType` |
| Zeitstempel | `timestamp` |
| Personen-ID | `personID` |
| Personen-Quell-ID | `personKey.sourceID` |
| Quelltyp der Person | `personKey.sourceType` |
| ID der Quellinstanz der Person | `personKey.sourceInstanceID` |
| Ursprungsschlüssel der Person | `personKey.sourceKey` |
| Datum des Augenblicks | `leadOperation.interestingMoment.date` |
| Momentenbeschreibung | `leadOperation.interestingMoment.description` |
| Momentquelle | `leadOperation.interestingMoment.source` |
| Momenttyp | `leadOperation.interestingMoment.type` |
| Journey-ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| Knoten-ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

## Übersichtsvideo

>[!VIDEO](https://video.tv.adobe.com/v/3448692/?captions=ger&learn=on)
