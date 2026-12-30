# <a name="optische-anpassungen"></a> 11. Optische Anpassungen
Unterschiedliche Anwendungsfälle bringen unterschiedliche Anforderungen an das User Interface einer Anwendung mit. Im Standard ist das Interface von APEX eher schlicht gehalten, es lässt sich jedoch durch Kombination von Einstellungen der Komponenten und eigenem CSS-Code umfangreich anpassen.

CSS-Code ermöglicht es Entwicklern, die gestalterischen Attribute von Seiten, Regionen und Items über den Standard hinaus anzupassen. CSS besteht aus einer Liste von Regeln, die dem Web-Browser beschreiben, wie bestimmte Elemente einer Webseite dargestellt werden sollen. Damit nicht für jedes Element eine eigene Liste an Regeln definiert werden muss, können identische Elemente in Klassen zusammengefasst werden.  

## <a name="dark-mode"></a>11.1 Dark-Mode
Sowohl für die Entwicklungsumgebung als auch für die fertige Anwendung lässt sich ein Dark-Mode aktivieren. Für letztere wird dieser in den Theme-Einstellungen der Anwendung festgelegt.
- Öffnen Sie zunächst Ihre **Anwendung** aus dem APP Builder. Klicken Sie in der Leiste am unteren Bildschirmrand auf **Customize** und dann auf **Theme Roller**. Sollte die untere Leiste versteckt sein, bewegen Sie den Mauszeiger an den unteren Rand des Browsers. Über die Leiste können Sie das Theme ändern sowie weitere CSS-Anpassungen durchführen.  

![](../../assets/Kapitel-11/Optisch_01.png) 

- Wählen Sie unter **Style** das Theme **Vita – Dark** und setzen Sie es als aktuelles Theme, indem sie auf den **Save** Button klicken.  

![](../../assets/Kapitel-11/Optisch_02.png) 

Ihre erstellte Anwendung sollte nun wie folgt aussehen:  

![](../../assets/Kapitel-11/Optisch_03.png) 
 
## <a name="anpassung-des-login-screens"></a>11.2 Anpassung des Login-Screens
Nach diesem Kapitel hat Ihr Login-Screen ein Hintergrundbild und sieht somit ansprechender aus.
- Öffnen Sie zunächst den **App Builder** und klicken Sie anschließend auf die von Ihnen erstellte **Anwendung**. 
- Klicken Sie auf die **Seite 9999 - *Login Page***. 

![](../../assets/Kapitel-11/Optisch_04.png) 

Ein Template enthält alle Elemente, die Benutzer zum Erstellen eine Seite benötigen, inklusive von Beispielen zu den Elementen, damit Entwickler sehen können, wie die einzelnen Elemente zu verwenden sind. Immer wenn eine neue Seite in APEX angelegt wird, muss für diese ein Template ausgewählt werden. Entwickler haben die Möglichkeit, vorhandene Templates zu bearbeiten oder neue anzulegen.  
- Wählen Sie die **Region APEX Tutorial** aus. Ändern Sie dort den **Namen** zu ***Log In***. 
- Abschließend speichern Sie die Seite.

![](../../assets/Kapitel-11/Optisch_05.png) 

- Das Application Icon kann in den ***Shared Components*** geändert werden. 

![](../../assets/Kapitel-11/Optisch_07.png) 

- Klicken Sie unter **User Interface** auf den Eintrag ***User Interfaces Attributes***.

![](../../assets/Kapitel-11/Optisch_08.png)  

- Klicken Sie hier auf ***Change Icon***.

![](../../assets/Kapitel-11/Optisch_09.png) 

- Hier können Sie ein eigenes Logo hochladen oder eins von den vorhanden auswählen. Ebenfalls können Sie hier die Farbe des Logos bestimme. Wählen Sie beispielsweise das ***APEX Icon in blau*** und klicken anschließend ***Save Icon***.  

![](../../assets/Kapitel-11/Optisch_10.png)  

- Sie können nun die getätigten Veränderungen auf Ihrer Seite sehen.
- Über dem Titel der Region wird ein Icon angezeigt, das die Identifikation der Anwendung unterstützen kann. 

![](../../assets/Kapitel-11/Optisch_11.png)  

- Das Hintergrundbild für die Login Seite muss als nächstes in der Anwendung hochgeladen werden. Klicken sie hierzu wieder auf ***Shared Components***.  
- Klicken Sie dann unter **Files** auf den Eintrag ***Static Application Files***.

![](../../assets/Kapitel-11/Optisch_12.png)  

Unter den Static Application Files können Sie Ihre eigenen Dateien hochladen und verwalten. Dies bietet sich besonders bei Bildern, CSS- und JavaScript-Dateien an. Dateien unter Static Application Files werden bei Anwendungsexporten mit exportiert. 
- Klicken Sie auf den Button **Create File**. 

![](../../assets/Kapitel-11/Optisch_13.png)

- **Directory** stellt in Textform den Ordnerpfad zu Ihrer Datei dar. Geben Sie hier ***img*** ein, damit Ihre Datei in den **Ordner *img*** geladen wird. Laden Sie die Datei background.png in dem Feld **Content** hoch. Klicken Sie anschließend auf **Create**.  

![](../../assets/Kapitel-11/Optisch_14.png)  

- Ihre hochgeladene Datei wird nun angezeigt. 
Klicken Sie anschließend auf den **Edit Page 9999** Button in der **Breadcrumb Leiste**, um direkt in den Page Designer zur Login Page zu kommen. 

![](../../assets/Kapitel-11/Optisch_15.png)

- Fügen Sie als nächstes eine **Static Content Region** zur Position **Background Image** hinzu und nennen diese Image.

![](../../assets/Kapitel-11/Optisch_16.png)

- Ändern Sie das **Template** der Region zu **Image**. Zuletzt muss noch die **File URL** vom zuvor hochgeladen Image angegeben werden. Geben Sie hier bitte **#APP_FILES#img/background.png** ein.

![](../../assets/Kapitel-11/Optisch_17.png)


- Klicken Sie auf den Button **Save and Run Page**, um sich die überarbeitete Seite anzuschauen. 
Sie sehen nun die von Ihnen getätigten Änderungen. 

![](../../assets/Kapitel-11/Optisch_18.png)
