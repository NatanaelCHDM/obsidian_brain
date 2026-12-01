---
Sujet: Latex
Type: Cours
Date:
Source:
Context: Ynov Toulouse Campus
Persona:
tags:
---

Sur Overleaf

Le langage de Latex : Distribution
Le compilateur de Latex : Compilateur


Sous windows


| Langage  | Compilateur |
| -------- | ----------- |
| Miktex   | Tex Maker   |
| Tex live | Tex Studio  |


# Initialisation

\documentclass[12pt,a4paper]{article}  % Type de document

% ---------- PACKAGES DE BASE ----------
\usepackage[utf8]{inputenc}   % Encodage des caractères
\usepackage[T1]{fontenc}      % Encodage des fontes
\usepackage[french]{babel}    % Langue française
\usepackage{graphicx}         % Pour insérer des images
\usepackage{amsmath, amssymb} % Symboles et maths
\usepackage{geometry}         % Mise en page
\usepackage{setspace}         % Gestion de l'espacement
\usepackage{xcolor}           % Couleurs du texte
\usepackage{hyperref}         % Liens cliquables (sommaire, URL…)

% ---------- CONFIGURATION DE PAGE ----------
\geometry{margin=2.5cm}       % Marges
\setstretch{1.2}              % Interligne
\setlength{\parskip}{0.5em}   % Espace entre paragraphes

% ---------- MÉTADONNÉES DU DOCUMENT ----------
\title{Titre de ton projet ou cours}
\author{Ton prénom et ton nom}
\date{\today}                 % Date du jour automatique (ou la remplacer)

% ---------- DÉBUT DU DOCUMENT ----------
\begin{document}

\maketitle                    % Génère le titre

\tableofcontents              % (Optionnel) Génère une table des matières
\newpage                      % Passe à la page suivante

\section{Introduction}
Ceci est ton premier paragraphe. Tu peux écrire ici ton introduction ou ton résumé.

\section{Développement}
Ici, tu écris ton texte principal.  
Tu peux créer des sous-parties :
\subsection{Sous-partie 1}
Texte de la sous-partie.

\subsection{Sous-partie 2}
Autre sous-partie avec du contenu. Tu peux aussi insérer une image :

\begin{center}
\includegraphics[width=0.5\textwidth]{images/exemple.png}
\end{center}

\section{Conclusion}
Résumé, conclusion, perspectives...

\end{document}



Titre :
Alignement :
Saut de page : \newpage
