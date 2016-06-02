# Welcome to the fixlogbrowser wiki!

## Introduction

fixlogbrowser is a tool intended to help investigation on FIX log files.
It's meant to be used by any person which want to investigate on a FIX log (a developer, a product manager...)

Let's see what are FIX, logs and browser notions.
- FIX is a communication protocol used by financial companies to electronically exchange securities.
- logs are usually one or more files which contain messages two compagnies exchanged.
- to browse means here "reading relevant fix messages the easiest way into a fix log".

fixlogbrowser is a notepad++ plugin, it means you must install notepad++ to use it.


## Why a notepad++ plugin ?

Answer : Today notepad++ can seem a bit outdated (created in 2003), however each developer have notepad++ installed on his computer, because it's widely used by developer and fast to start.

## Wait ! notepad++ belongs to windows world and I'm a unix guy...
Answer : You can run notepad++ on an unix system by using wine for instance. Also you can develop/build/use fixlogbrowser by using wine.
At first I developed fixlogbrowser on Ubuntu.

## I want to try that plugin right now !
Answer : Although it goes against standard development recommandations, you can find the latest version of that fixlogbrowser plugin in the git repository. The name is "fixlogbrowser.dll".

To use it : 

1) copy it into plugins/ directory where you installed notepad++ and restart notepad++.

2) copy into a new tab the content of https://github.com/thomascolomba/fixlogbrowser/wiki/FIX-log-file-example

3) open menu "Plugins" > "fixlogbrowser" > choose the feature you want to use

***

That's all for now dear readers.