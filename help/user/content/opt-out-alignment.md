---
title: Abmeldungen für E-Mails an [!DNL Marketo Engage] ausrichten
description: Erfahren Sie, wie Sie E-Mail-Abmeldungen über [!DNL Journey Optimizer B2B Edition], [!DNL Experience Platform] und eine Produktions-[!DNL Marketo Engage]-Instanz hinweg ausgerichtet halten können.
feature: Setup, Channels
role: Admin, User
autotag-review: '2026-10-06T17:03:28.864Z'
TQID: 'https://experienceleague.adobe.com/u8z1-RuRtIAz1Ejr2hE5hT7-h4BziipgnhVYar50Bzo'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: 4515ee43-e3ce-55db-9ba1-60b2b42b9d75
    internal-label: Privacy
  - id: a4b836d9-ffdd-4df3-a62a-f78b830cf059
    internal-label: Journeys
  - id: d77af7eb-afc3-53f3-a50c-dabc0d05ecfd
    internal-label: Channels
  - id: f01b5556-e951-40ba-8625-2e3001864f2b
    internal-label: Communication channels
subfeature_v2:
  - id: ff0c35fa-aa7e-4050-a37c-198fcacd09e6
    internal-label: Email channel
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: bf630917cb9c6c5542dcbde3f9fd5707c87ca636
workflow-type: tm+mt
source-wordcount: '1219'
ht-degree: 1%
---
# Abmeldungen von E-Mails an [!DNL Marketo Engage] ausrichten {#align-opt-outs}

Wenn Sie auch eine Produktions-[!DNL Marketo Engage]-Instanz verwenden, können Sie E-Mail-Opt-outs (Abmeldungen) in [!DNL Journey Optimizer B2B Edition], [!DNL Experience Platform] und [!DNL Marketo Engage] aufeinander abgestimmt lassen. Eine Person, die sich in einem System abmeldet, wird dann in allen unterdrückt. Eine Produktions-[!DNL Marketo Engage]-Instanz ist optional. Daher gilt diese Seite nur, wenn Sie eine verwenden. Informationen dazu, wie [!DNL Journey Optimizer B2B Edition] das Einverständnis beim Senden auswertet, finden Sie unter [Einverständnisvoreinstellungen](./channels-consent-preferences.md).

## Betroffene Systeme {#align-systems}

| System | Rolle bei der Ausrichtung des Opt-outs |
| --- | --- |
| [!DNL Experience Platform] ([!DNL Real-Time CDP]) | Der Profilspeicher und die Datenquelle für [!DNL Journey Optimizer B2B Edition]. Es enthält das Einverständnisattribut, das von allen Quellen aktualisiert wird. |
| [!DNL Journey Optimizer B2B Edition] | Sendet E-Mails und erfasst Abmeldungen über ein E-Mail-Abmeldeereignis. |
| [!DNL Marketo Engage] Instanz für [!DNL Journey Optimizer B2B Edition] bereitgestellt | Eine Hintergrundinstanz, die den E-Mail-Versand und die Workflows für [!DNL Journey Optimizer B2B Edition] unterstützt. Es ist nicht kundenorientiert, und Sie verwenden es nicht direkt. |
| Produktions-[!DNL Marketo Engage]-Instanz | Ihre primäre [!DNL Marketo Engage]-Instanz. Es kann Aktionen ausführen, die von [!DNL Journey Optimizer B2B Edition] ausgelöst werden, gibt jedoch keine Daten für [!DNL Journey Optimizer B2B Edition] frei. Seine Daten erreichen [!DNL Experience Platform] nur, wenn Sie ihn als Quellverbindung einrichten. |

Das folgende Diagramm zeigt, wie Opt-outs für jede Ausrichtungsoption, die weiter unten auf dieser Seite beschrieben wird, zwischen diesen Systemen wechseln.

![Drei Optionen richten das E-Mail-Einverständnis für Journey-E-Mails aus, [!DNL Marketo Engage] und [!DNL Experience Platform].](./assets/opt-out-alignment-overview.svg){width="800" zoomable="yes"}

## Wie das Einverständnis gespeichert wird {#align-consent-storage}

Alle Quellen aktualisieren ein einzelnes Einverständnisattribut (Opt-in oder Opt-out) für das Profil [!DNL Experience Platform]. [!DNL Journey Optimizer B2B Edition] und [!DNL Marketo Engage] schreiben beide in dasselbe Attribut. Separat wird ein Abmeldeereignis generiert, wenn sich eine Person über eine E-Mail abmeldet, sowohl in [!DNL Journey Optimizer B2B Edition] als auch in [!DNL Marketo Engage].

| System | Feld | Werte |
| --- | --- | --- |
| [!DNL Experience Platform] (Quelle der Wahrheit für [!DNL Journey Optimizer B2B Edition]) | `consents.marketing.email.val` | `n` (Opt-out) oder kein Wert |
| [!DNL Marketo Engage] | `unsubscribed` | `TRUE` / `FALSE` |

Die Quellverbindung [!DNL Marketo Engage] ist `unsubscribed` `consents.marketing.email.val` zugeordnet. `TRUE` wird zu `n`. `FALSE` führt zu keinem Wert, was [!DNL Journey Optimizer B2B Edition] als „Opt-in“ behandelt.

>[!CAUTION]
>
>Die Felder verwenden verschiedene Werteformate und Bedeutungen. Beispiel: In [!DNL Marketo Engage] bedeutet `unsubscribed = TRUE` die Person, die abgemeldet hat, während in [!DNL Experience Platform] `val = n` die Person bedeutet, dass sie abgemeldet hat. Ordnen Sie die Werte sorgfältig zu.
>
>Da [!DNL Journey Optimizer B2B Edition] und [!DNL Marketo Engage] in dasselbe Einverständnisattribut schreiben, kann die Synchronisierung nur für das Attribut dazu führen, dass beim letzten Update frühere überschrieben und Feedback-Schleifen erstellt werden. Mit den folgenden Optionen wird dies vermieden, indem das Abmeldeereignis oder das Ereignis einer einzelnen Quelle synchronisiert wird.

## Synchronisierungsplan {#align-sync-schedule}

[!DNL Journey Optimizer B2B Edition] und [!DNL Experience Platform] synchronisieren das Einverständnis im Hintergrund nach einem asymmetrischen Zeitplan:

* [!DNL Journey Optimizer B2B Edition] bis [!DNL Experience Platform]: etwa alle 4 Stunden
* [!DNL Experience Platform] bis [!DNL Journey Optimizer B2B Edition]: etwa alle 24 Stunden

[!DNL Marketo Engage] Daten, die über eine Quellverbindung in [!DNL Experience Platform] eintreten, werden in etwa alle 15 Minuten gestreamt.

>[!NOTE]
>
>Bei den Latenzen auf dieser Seite handelt es sich um ungefähre Werte, die während des Tests beobachtet wurden. Es handelt sich nicht um Service-Level-Verpflichtungen.

## Ausrichtungsoptionen {#align-options}

Die folgenden Optionen decken beide Synchronisierungsrichtungen ab. Die Optionen 1 und 2 senden Opt-outs von [!DNL Journey Optimizer B2B Edition] an [!DNL Marketo Engage]. Option 3 sendet Opt-outs von [!DNL Marketo Engage] an [!DNL Journey Optimizer B2B Edition] und unterstützt auch das Opt-in.

| | Option 1: Journey-Aktion | Option 2: Zielgruppenaktivierung | Option 3: [!DNL Marketo Engage] Abmeldeseite |
| --- | --- | --- | --- |
| Richtung | [!DNL Journey Optimizer B2B Edition] bis [!DNL Marketo Engage] | [!DNL Journey Optimizer B2B Edition] bis [!DNL Marketo Engage] | [!DNL Marketo Engage] bis [!DNL Journey Optimizer B2B Edition] |
| Wo das Abo-Storno erfasst wird | [!DNL Journey Optimizer B2B Edition] | [!DNL Journey Optimizer B2B Edition] | [!DNL Marketo Engage] |
| Ungefähre Latenz | Etwa 30 Minuten | Ungefähr 24-48 Stunden | Ungefähr 24 Stunden |

### Option 1: Journey-Aktion {#align-option-journey}

Eine [!DNL Journey Optimizer B2B Edition] Personen-Journey überwacht das Abmeldeereignis und ruft eine [!DNL Marketo Engage]-Kampagne direkt auf. Diese Option ist die schnellste und bietet nahezu in Echtzeit Unterdrückung. Die Änderung kehrt über die vorhandene [!DNL Marketo Engage]-Quellverbindung zu [!DNL Experience Platform] zurück.

![Eine Person-Journey fordert eine [!DNL Marketo Engage]-Kampagne auf, eine E-Mail zur Abmeldung und Synchronisierung des Einverständnisses aufzuzeichnen.](./assets/opt-out-option-1-journey-action.svg){width="800" zoomable="yes"}

**Datenfluss:**

1. Eine Person meldet sich über eine [!DNL Journey Optimizer B2B Edition]-E-Mail ab. Dadurch wird das Ereignis `directMarketing.emailUnsubscribed` generiert, dessen Gültigkeitsbereich `mailingKey.sourceType` ist.
1. Eine Person Journey überwacht das Ereignis und führt die Aktion **Kampagne anfragen** aus.
1. Eine Trigger-Kampagne in der Produktions-[!DNL Marketo Engage]-Instanz führt einen **Datenwert ändern**-Flussschritt aus, der `unsubscribed` auf `TRUE` setzt.
1. Die Aktualisierung kehrt über die [!DNL Marketo Engage]-Quellverbindung zu [!DNL Experience Platform] zurück.

Die Abmeldung erreicht [!DNL Experience Platform] auch direkt über die Hintergrundsynchronisierung von [!DNL Journey Optimizer B2B Edition] (ca. 4 Stunden).

**Latenz:** Etwa 30 Minuten. Dazu gehören [!DNL Journey Optimizer B2B Edition] bis [!DNL Marketo Engage] (nahezu in Echtzeit), die intelligente Kampagne [!DNL Marketo Engage] und [!DNL Marketo Engage] bis [!DNL Experience Platform] (etwa 15 Minuten).

**Wie Sie eingerichtet haben:**

* In [!DNL Journey Optimizer B2B Edition]: die Integration mit der Produktions-[!DNL Marketo Engage]-Instanz, die XDM-Ereigniskonfiguration für `emailUnsubscribed` (einschließlich `mailingKey.sourceType`) und eine Personen-Journey mit der Aktion **Kampagne anfordern**.
* In [!DNL Marketo Engage]: ein operationelles Programm mit einer Trigger-Kampagne für **Anfragekampagne**, die ausgeführt wird, um **Datenwert ändern**.

**Vorteile:**

* Schnellste der drei Optionen.
* Der Bereich wurde von `sourceType` festgelegt, sodass nur Abmeldungen, die ihren Ursprung in [!DNL Journey Optimizer B2B Edition] haben, weitergegeben werden.

**Überlegungen:** Sie müssen eine Journey-Aktion und eine empfangende Smart-Kampagne erstellen und verwalten.

### Option 2: Zielgruppenaktivierung {#align-option-audience}

[!DNL Experience Platform] erstellt eine Zielgruppe aus dem Abmeldeereignis und aktiviert sie für [!DNL Marketo Engage]. Die Logik lebt in [!DNL Experience Platform]. Zur Unterstützung des Opt-ins ist ein zeitbasiertes Kriterium erforderlich.

![[!DNL Experience Platform] aktiviert eine Zielgruppe zum Abmelden von [!DNL Marketo Engage], bei der eine Kampagne Opt-outs aufzeichnet.](./assets/opt-out-option-2-audience-activation.svg){width="800" zoomable="yes"}

**Datenfluss:**

1. Eine Person meldet sich über eine [!DNL Journey Optimizer B2B Edition]-E-Mail ab, und das Abmeldeereignis wird an [!DNL Experience Platform] gesendet.
1. In [!DNL Experience Platform] wird eine Zielgruppe anhand eines zeitbasierten Opt-in-Kriteriums auf dem Abmeldeereignis erstellt.
1. Die Zielgruppe wird für [!DNL Marketo Engage] über das Ziel [!DNL Marketo Engage] aktiviert.
1. Eine [!DNL Marketo Engage] intelligente Kampagne liest die Zielgruppenzugehörigkeit und setzt `unsubscribed` auf `TRUE`.

**Latenz:** Etwa 24-48 Stunden. Dazu gehören [!DNL Journey Optimizer B2B Edition] bis [!DNL Experience Platform] (etwa 4 Stunden), [!DNL Experience Platform] Batch-Segmentierung (alle 24 Stunden), Aktivierung (etwa 2 Stunden), die [!DNL Marketo Engage] Smart-Kampagne und [!DNL Marketo Engage] bis [!DNL Experience Platform] (etwa 15 Minuten).

**Wie Sie eingerichtet haben:**

* In [!DNL Experience Platform]: eine Zielgruppe basierend auf dem Abmeldeereignis (nicht dem freigegebenen Einverständnisattribut), einem zeitbasierten Kriterium für das Opt-in und einem [!DNL Marketo Engage]-Ziel mit Aktivierung.
* In [!DNL Marketo Engage]: eine intelligente Kampagne, die die Zielgruppenzugehörigkeit liest und **Datenwert ändern** ausführt.

**Vorteile:**

* Wird basierend auf dem Ereignis und nicht auf dem freigegebenen Attribut erstellt, wodurch Feedback-Schleifen vermieden werden.
* Das zeitbasierte Kriterium entfernt Personen aus der abgemeldeten Zielgruppe, wenn sie sich für die Abmeldung anmelden.

**Überlegungen:**

* Langsamer als die anderen Optionen, da dies vom Batch-Segmentierungsplan abhängt.
* Weitere Systeme zum Ausrichten ([!DNL Journey Optimizer B2B Edition] bis [!DNL Experience Platform], [!DNL Experience Platform] bis [!DNL Marketo Engage] und [!DNL Marketo Engage] bis [!DNL Experience Platform]).

### Option 3: [!DNL Marketo Engage] Abmeldeseite {#align-option-marketo-page}

Statt eine [!DNL Journey Optimizer B2B Edition]-Abmeldeseite zu verwenden, verwenden Sie die [!DNL Marketo Engage]-Abmeldeseite in Ihrer Produktionsinstanz. Wenn eine Person das Abonnement beendet, setzt [!DNL Marketo Engage] das Feld `unsubscribed` der Person auf `TRUE`. Die Quellverbindung [!DNL Marketo Engage] synchronisiert den Personendatensatz mit [!DNL Experience Platform] und ordnet das Feld dem Einverständnisattribut zu. Die Hintergrundsynchronisierung übergibt dann die Änderung an [!DNL Journey Optimizer B2B Edition].

![[!DNL Marketo Engage] Abmeldungen aktualisieren [!DNL Experience Platform] Profile, um Journey-E-Mails zu unterdrücken.](./assets/opt-out-option-3-marketo-unsubscribe-page.svg){width="800" zoomable="yes"}

**Datenfluss:**

1. Eine Person meldet sich über die Abmeldeseite [!DNL Marketo Engage] (oder über ein Web-Formular oder eine CRM-Aktualisierung) ab. [!DNL Marketo Engage] legt `unsubscribed` im Personendatensatz auf `TRUE` fest.
1. Die Quellverbindung [!DNL Marketo Engage] synchronisiert den Personendatensatz mit [!DNL Experience Platform] und ordnet `unsubscribed` `consents.marketing.email.val` zu (auf `n` gesetzt).
1. Bei der Hintergrundsynchronisierung wird das aktualisierte Einverständnisattribut von [!DNL Experience Platform] an [!DNL Journey Optimizer B2B Edition] übergeben.
1. Die Person wird in [!DNL Journey Optimizer B2B Edition] unterdrückt.

**Latenz:** Etwa 24 Stunden. Dazu gehören [!DNL Marketo Engage] bis [!DNL Experience Platform] (etwa 15 Minuten) und [!DNL Experience Platform] bis [!DNL Journey Optimizer B2B Edition] (etwa 24 Stunden).

**Wie Sie eingerichtet haben:** Die vorhandenen [!DNL Marketo Engage] Abmeldeoptionen (E-Mail, Web-Formular oder CRM) und die vorhandene [!DNL Marketo Engage] Quellverbindung in [!DNL Experience Platform].

**Vorteile:**

* Verwendet die vorhandene Quellverbindung erneut, sodass nur wenig neues Setup erforderlich ist.
* Bietet einen Pfad für Abmeldungen und Opt-in.

**Überlegungen:**

* Abmeldungen, die auf der Abmeldeseite [!DNL Marketo Engage] erfolgen, sind nicht in [!DNL Journey Optimizer B2B Edition] E-Mail-Berichten enthalten.
* Die Durchsetzung in [!DNL Journey Optimizer B2B Edition] dauert aufgrund der Hintergrundsynchronisierung von [!DNL Experience Platform] etwa 24 Stunden.

## Opt-in-Empfehlung {#align-opt-in}

Opt-in für die Route [!DNL Marketo Engage] beibehalten. Die erneute Zustimmung hat ihren Ursprung in [!DNL Marketo Engage] und fließt durch denselben Quellverbindungspfad wie Option 3, anstatt durch ein separates in [!DNL Journey Optimizer B2B Edition] erstelltes Präferenzzentrum.

![[!DNL Marketo Engage] Opt-ins aktualisieren [!DNL Experience Platform] Profile, um die Berechtigung zum Journey von E-Mails wiederherzustellen.](./assets/opt-in-marketo-route.svg){width="700" zoomable="yes"}

1. Eine Person meldet sich über ein [!DNL Marketo Engage]-Web-Formular wieder an oder ein Vertriebsmitarbeiter aktualisiert den Datensatz im CRM.
1. Die Quellverbindung [!DNL Marketo Engage] synchronisiert den Personendatensatz mit [!DNL Experience Platform]. Wenn `unsubscribed` auf `FALSE` gesetzt ist, wird das Einverständnisattribut gelöscht und die Person wird als Opt-in behandelt.
1. Die Person ist erneut berechtigt, E-Mails von [!DNL Journey Optimizer B2B Edition] zu erhalten.

Diese Route verwendet vorhandene Setups wieder, behält einen einzigen Ursprung für das erneute Einverständnis bei und vermeidet das Schreiben des freigegebenen Einverständnisattributs aus mehreren Systemen, wodurch Überschreibungs- und Feedback-Schleifenrisiken auftreten. Wenn Sie Option 2 verwenden, verwenden Sie auch das zeitbasierte Kriterium der Zielgruppe, damit Personen, die sich gegen die Abmeldung von der Zielgruppe entscheiden.
