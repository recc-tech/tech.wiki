This page explains the process for creating bilingual slides in ProPresenter.
Each slide will have the French text above and the English text below.

## Example Output

<img width="100%" alt="Screenshot 2026-11-14 at 19 42 36" src="https://github.com/user-attachments/assets/91cacab0-b27e-4d37-b0f6-eceb95d3c3de" />

## Example Input

Start by getting the lyrics into a single text file, with the full English version followed by the full French version.

> [!IMPORTANT]
> The English and French text should line up correctly: if the chorus has 4 lines in the English version, the French chorus must also have 4 lines.
> This is likely to be the most time-consuming part of the process, but it is crucial to ensure the slides come out correctly.

Use your favourite text editor to edit the two sets of lyrics.
Real programmers use vim and tmux, but the Notes app should work too.
It may be convenient to open the English and French versions side-by-side at first, then cut and paste the French text into the English document at the end.

For example:

```
Title: Open The Eyes Of My Heart - Ouvre les yeux de mon coeur


Chorus
Open the eyes of my heart Lord
Open the eyes of my heart
I want to see You
I want to see You

Bridge
To see You high and lifted up
Shining in the light of Your glory
Pour out Your power and love
As we sing holy holy holy

Turnaround
Holy holy holy
Holy holy holy
Holy holy holy
I want to see You

Tag
I want to see You
I want to see You


Chorus
Ouvre les yeux de mon cœur Père
Ouvre les yeux de mon cœur
Je désire te voir
Je désire te voir

Bridge
Élevé au plus haut des cieux
Rayonnant de l’éclat de ta gloire
Répands ton amour ta force
Alors que nous chantons Tu es saint

Turnaround
Tu es saint tu es saint
Tu es saint tu es saint
Tu es saint tu es saint
Je désire te voir

Tag
Je désire te voir
Je désire te voir
```

## Steps

1. Import the lyrics into ProPresenter (e.g., `File > Import > File...` or `File > Import > Text from Clipboard...`).
    1. Choose 2 delimiters per slide (i.e., 2 lines in each language, for a total of 4 per slide).
    2. In the "Bilingual" theme, choose the "Down" theme slide.

<img width="455" height="725" alt="Screenshot 2026-11-14 at 19 05 18" src="https://github.com/user-attachments/assets/836b00bb-a2eb-48ac-a90c-541e9d0699a8" />
<img width="100%" alt="Screenshot 2026-11-14 at 19 06 49" src="https://github.com/user-attachments/assets/49a7f742-4329-4417-99d7-631bbcc0c893" />

2. For each slide in the *top* language (French, in this case), change the theme slide to "Up"
    1. Select all the slides, right-click, and click > Themes > Bilingual > Up.

<img width="100%" alt="Screenshot 2026-11-14 at 19 13 40" src="https://github.com/user-attachments/assets/74f2d427-c3a4-40a5-bd2b-85c4c4eb0972" />

3. Interleave the two languages, with the "Up" slides first in each pair. In other words, the French text should precede the corresponding English words.

<img width="100%" alt="Screenshot 2026-11-14 at 19 15 31" src="https://github.com/user-attachments/assets/290f73a1-64f7-438b-ac8d-e0fb6d281308" />

4. Correct the groups (chorus, bridge, etc.)
    1. Right-click > Group.
    2. This is important because the Reflow editor doesn't allow merging slides across groups.

<img width="100%" alt="Screenshot 2026-11-14 at 19 20 47" src="https://github.com/user-attachments/assets/c90b8572-2a7a-4ec9-ac06-49c9566689c1" />

5. In the Reflow editor, you should now see that
    1. slide 1 is blank,
    2. slide 2 has English text,
    3. slide 3 is blank,
    4. slide 4 has English text,
    5. etc.

<img width="100%" alt="Screenshot 2026-11-14 at 19 24 10" src="https://github.com/user-attachments/assets/d404d587-9949-41fc-97a3-6533d41dc4e4" />

6. Put your cursor at the beginning of slide 2 and hit backspace. This should combine slides 1 and 2. Repeat for each pair of slides. After this, every slide should have both languages.

<img width="100%" alt="Screenshot 2026-11-14 at 19 33 36" src="https://github.com/user-attachments/assets/fbcd235a-a979-4eb0-ba3c-e775c564af10" />

7. Apply the "Final" theme slide to every slide.

<img width="100%" alt="Screenshot 2026-11-14 at 19 41 13" src="https://github.com/user-attachments/assets/2299a360-6388-4ed6-852b-02f6447be157" />

You should now have bilingual slides all ready to go!

<img width="100%" alt="Screenshot 2026-11-14 at 19 42 36" src="https://github.com/user-attachments/assets/91cacab0-b27e-4d37-b0f6-eceb95d3c3de" />

## Explanation

<img width="100%" alt="bilingual-lyrics" src="https://github.com/user-attachments/assets/b64eaa86-f846-4e4a-addb-cec62dc03a7c" />
