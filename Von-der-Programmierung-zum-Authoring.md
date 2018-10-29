APIs sind Schnittstellen zwischen 2 Softwarekomponenten oder Tools. Sammlung aus Methoden, Klassen, Datenstrukturen, etc. API schreibt uns nicht vor, in welcher Weise sie verwendet werden soll. Alles was da ist, können wir verwenden, wie wir es wollen.

SDKs enthalten oft eine API, jedoch auch Zusatzprogramme - eine Sammlung von Dienstprogrammen, die uns bei der Entwicklung unterstützen; SDL2 war eine SDK.

Frameworks enthalten SDKs, jedoch gibt es noch ein Gerüst dazu, was uns zeigt, wie das Projekt strukturiert werden kann. Wir füllen nur ein Grundgerüst aus, an dem wir uns orientieren und in das wir unseren Quelltext hineinschreiben; Mono ist ein Framework.

Bei der IDE kommt der Grafische Editor noch mit dazu, kann aber auch komplett losgelöst sein von der SDK oder API. Bei VS ist es völlig egal, welche Art von Projekt wir damit machen; bei Eclipse oder NetBeans eher nicht, die basieren auf Java.

Authoring Systems sind Autorenwerkzeuge. Sie kommen klassisch ohne Programmierung aus, es muss aber eine Programmierschnittstelle vorhanden sein. Üblicherweise werden hier Skriptsprachen verwendet, da sie in den allermeisten Fällen interpretiert, während das Spiel läuft; Unity Editor ist beispielsweise ein Autorenwerkzeug für multimediale Inhalte. Begriff hat sich eigentlich überall, leider bis auf die Gamesbranche, durchgesetzt. Unterscheidung zu Engines ist wichtig.

In den 80er Jahren sind die ersten Grafikengines aufgekommen. Lucasfilm beispielsweise benutzte dies, um seine phänomenalen Filme auch als Spiele anbieten zu können. So musste man nicht jedes Spiel von Grund auf neu programmieren, sondern konnten von Spiel zu Spiel weiterverwendet werden.

1990 erschienen die ersten 2,5D-Engines. Alles wird immernoch zweidimensional gerendert. Es wird ein dreidimensionaler Eindruck erzeugt, indem zweidimensionale Bilder übereinandergelegt werden; beispielsweise die DOOM-Engine mit ihren 2D-Sprites.

Erst ab 1995 kamen echte 3D-Engines auf. Am Anfang noch für Filme, dann mit dem Geld der Filmindustrie erste Filmadaptationen. Revolution geschah durch die Quake und Unreal Engine.

Engines haben Vor- und Nachteile:

Sie beschleunigen erheblich die Spielentwicklung, ist plattformunabhängig, etc. Ein großer Nachteil ist aber ein Fehlen von Know-How und seine Umschichtung auf Engine-Anbietern und Engine-Programmierern. Skripte sind bis zu 15x langsamer als Maschinencode. Ein Nachteil sind ebenfalls teilweise extreme Lizenzkosten (z.B. 350.000$ für Unreal Engine 3 Basis-Framework). Viele Game Designer haben schlicht keine Ahnung mehr von Programmierung, dieser Trend dreht sich jedoch gerade ganz massiv um.

Diese Verlagerung des Know-Hows über die nächsten 10 Jahre schadete der Gamesbranche enorm. Die Engine-Entwickler haben sich alle guten Programmierer gekrallt und sich diese Dienste dann auch gut bezahlen lassen. Das erklärt auch, wieso Unity so beliebt wurde.

Viele Unternehmen schreiben ihre Engines weiterhin selbst, in C++ oder C#. Was es auch gibt ist eine Art Tauschkultur, in der kleine Entwicklerstudios sich gegenseitig ihre Engines lizenzieren.

Wenn ein zentrales Feature fehlt, schreibt man sich seine Engines meist selbst. Ein Beispiel war "Alone in the Dark", in der das Feuer und seine Lichtquelle ein solches Feature war.

Die 3D Engines Database listet fast 400 kostenlose Engines & Frameworks auf. Es gibt bedingt kostenlose Engines, wie UDK oder Game Maker. Aßerdem kommt diese Velfalt auch dadurch Zustande, dass die meisten Engines eine spezielle Aufgabe haben (z.B. Grafik- oder Rendering-Engines).

Die Engine selbst ist eine Art Laufzeitumgebung. Engines werden immer performanter, können immer mehr, müssen dementsprechend jedoch auch immer komplexer programmiert werden. Eigentlich wurden Engines dazu entwickelt, den Game Developern die Programmierarbeit abzunehmen. Jetzt werden die Engines aber immer aufwendiger, also müssen Game Developer immer besser programmieren können, um mit den Engines klarzukommen.

Wesentlich einfacher als klassische Programmierung ist so ein Authoring. Das gibt es auch schon wesentlich länger, die hießen damals nur Game Creation Systems. Man konfiguriert in einer Schnittstelle wie viele Sprites und Objekte man haben will, wie man sie auf dem Bildschirm platziert, etc. Sie waren ein großer Konfigurator. 

Jetzt haben wir eine divergente Entwicklung gesehen. Auf der einen Seite haben wir gamespezifische Game Creation Systems, auf der anderen Seite generelle GCS. In dem Moment, wo sie generalistisch sein sollen, muss man ihnen neue Verhaltensweisen beibringen. Dafür braucht man Skriptsprachen.

Was bedeutet das für uns?

Artikel von Volker Schamel "Von der Programmierung zum Authoring".

