1. Hervorhebung spannender Textstellen durch Hovern (Web)
 
html: 
<p> He glanced down again at his right leg. There was not much of it left. <span class="highlight">The cannon shell had taken him on the thigh, just above the knee, and now there was nothing but a great mess and a lot of blood.</span> But there was no pain.

screen.css: 
 .highlight {
    cursor: default;
    border-radius: 3px;
    padding: 0 2px;
    transition: color 0.4s ease;
}

.highlight:hover {
    color: rgb(232, 82, 53);
}

Markiert bestimmte Satzabschnitte mit einer eigenen Klasse. Fährt man mit der Maus darüber, ändert sich die Textfarbe über eine transition. 


2. Schriftgröße abhängig von der Mediengröße

p {
    font-size: 19px;
}

@media (max-width: 768px) {
    p {
        font-size: 14px;
    }
}

Um unschöne Zeilenumbrüche und zu große Schrift in der mobilen Version zu vermeiden wurde über @media die maximale Bildschirmweite definiert und die Schriftgröße dementsprechend angepasst. 


3. Sanftes Scrollen zu den festgelegten Sprungmarken

css:
html {
    scroll-behavior: smooth;
}

html:
<a href="#poison">Poison</a>

Durch scroll-behavior: smooth; wird nicht abrupt zwischen den Kapiteln hin und hergesprungen, sondern weich dorthin gescrollt. 