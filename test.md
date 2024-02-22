> **NOTE**
>
> Det er ønsket i den grad det er mulig at rettigheter til disker kun gis til driftsgrupper som følger navnepolicy så det er mulig å identifisere gruppeeier og at det er snakk om en driftsgruppe

For å gi tilgang til en disk for en gruppe

Kommandoer:

- `access disk [disktre]` 
		Vis hvilke grupper som har tilgang til et disktre.
		F. eks: "/uio/kant/usit-uait-u1"
- `access grant Lita2 [driftsgruppe] host kant [diskidentifikator]`
	- **driftsgruppe**
		Hvilken driftsgruppe som skal få til disken(e)
	- diskidentifikator:
		Hvilke disk(er) som skal gis tilgang til.
		F. eks: usit-uait-.* vil gi tilgang til alle disker som starter med usit-uait-