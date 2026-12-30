# <a name="plug-ins"></a>12. Plug-Ins

## <a name="pi-einleitung"></a>12.1 Einleitung

Plug-Ins sind Erweiterungen und ermöglichen es, APEX um benutzerdefinierte Elementtypen, Regionstypen, Prozesse und dynamische Aktionen zu erweitern. Komponenten, die auf Plug-Ins basieren, werden ähnlich wie die Standard APEX-Komponenten erstellt und gepflegt. Mit Plug-Ins können Entwickler angepasste Komponenten erstellen, um die Funktionalität, das Erscheinungsbild und die Benutzerfreundlichkeit Ihrer Anwendungen zu verbessern.  

Plug-Ins können dabei helfen, die Anwendung benutzerfreundlicher zu gestalten und Extras hinzuzufügen. Im Rahmen dieser Aufgabe werden zwei Plug-Ins eingebaut.  
Im Folgenden werden Sie Plug-Ins in Ihre Anwendung einbinden.  

>Weitere Plug-Ins außer die hier erwähnten finden Sie z.B. auf apex.world:  
[https://apex.world/ords/f?p=100:700](https://apex.world/ords/f?p=100:700)

## <a name="pi-plug-ins"></a>12.2 Plug-Ins

Für die Bearbeitung dieser Aufgaben werden wir ein Plug-In von folgender Seite verwenden: 

[https://api.github.com/repos/Dani3lSun/apex-plugin-apextooltip/zipball](https://api.github.com/repos/Dani3lSun/apex-plugin-apextooltip/zipball)  

Dieses Plugin ermöglicht es dem Entwickler, Tooltips bei Buttons, Feldern, Regionen, Berichten und weiteren Komponenten einzubauen.  
Das Plug-In muss zunächst heruntergeladen und entpackt werden.  

### <a name="plug-in-importieren"></a>12.2.1	Plug-In importieren

- Öffnen Sie zunächst den **App Builder** und Ihre **Anwendung**. Klicken Sie anschließend auf **Shared Components**.   

- Klicken Sie unter **Other Components** auf **Plug-Ins**.  

![](../../assets/Kapitel-12/Plugins_01.png) 

- Klicken Sie auf **Import**.  

![](../../assets/Kapitel-12/Plugins_02.png) 

- Laden Sie das Plug-In hoch. Es sollte in dem Ordner liegen, in welchen Sie das Plug-In entpackt haben:   
**…source\dynamic_action_plugin_de_danielh_apextooltip.sql**.

  Ziehen Sie diese Datei per **Drag and Drop** in das entsprechend Feld. Wählen Sie **Plug-in** als **File Type** und klicken Sie anschließend auf **Next**.  
  
![](../../assets/Kapitel-12/Plugins_03.png)  


- Klicken Sie erneut auf **Next**.  
 

![](../../assets/Kapitel-12/Plugins_04.png)


- Wählen Sie die Applikation aus, mit der Sie dieses Tutorial durchführen und klicken Sie auf **Install Plug-In**.  

![](../../assets/Kapitel-12/Plugins_05.png)

### <a name="plugin-einbinden"></a>12.2.2	Plugin einbinden

- Das Plug-In wurde nun installiert. Klicken Sie auf Ihre Applikation, um zurück zu gelangen. 

![](../../assets/Kapitel-12/Plugins_06.png)  

- Wählen Sie die Seite 2 - **STATES** aus.  

- Klicken Sie auf **Dynamic Actions** (Blitz-Symbol) und klicken Sie mit der **rechten Maustaste** unter **Page Load** auf **Create Dynamic Action**.  

![](../../assets/Kapitel-12/Plugins_07.png)

Dynamic Actions ermöglichen es Entwicklern, clientseitiges Verhalten ohne JavaScript festzulegen. Mit dem Assistenten zum Erstellen kann festgelegt werden, wann bestimmte Aktionen ausgeführt werden sollen und welche Elemente von diesen Aktionen betroffen sind.  
- Ändern Sie den Namen der Dynamic Action zu **Tooltip** und klicken Sie anschließend auf **Show**.  

- Ändern Sie nun die folgenden Felder:  
  | | |  
  |--|--|
  | **Identification** |
  | Action | APEX Tooltip [Plug-In]|  
  | **Settings** | 
  | Theme | *Light* |
  | Content Text | *Staat anlegen* |
  | **Affected Elements** |
  | Selection Type | *Button* | 
  | Button  |  *CREATE* |
  | | |

![](../../assets/Kapitel-12/Plugins_08.png)

- Starten Sie nun über den **Run** Button die Anwendung.  
- Wenn Sie nun mit der Maus über den Create Button fahren (hovern), wird der Tooltip eingeblendet.  

![](../../assets/Kapitel-12/Plugins_09.png)

Es gibt noch viele weitere Einstellungen bzw. **Plug-In Settings**, die Sie wie oben beschrieben, beliebig verwenden können. Probieren Sie gerne einige davon aus.