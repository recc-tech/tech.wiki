## Table of Contents

1. [Introduction](#introduction)
2. [Plan summary](#plan-summary)
3. [Announcement slides](#announcement-slides)
4. [Videos](#videos)
5. [Songs](#songs)
6. [Sermon notes](#sermon-notes)
7. [Extras](#extras)
    1. [Visuals notes](#visuals-notes)
    2. [Automations](#automations)

## Introduction

This is a guide to using Pro Presenter (Version 7) on the River’s Edge Community Church iMac.
This should feature everything you need to know in order to setup a full playlist for the service.
A video introduction to ProPresenter is also available at https://www.youtube.com/watch?v=tb7UatDBGAI if you want more details.

After you've set up the plan, use the checklist to ensure you're not forgetting anything: https://github.com/recc-tech/tech/labels/foh_setup_checklist.

## Plan Summary

The information you need to set up the playlist is available on Planning Center Online (https://services.planningcenteronline.com/dashboard/882849).
However, the detailed plan has a lot of information that isn't strictly necessary for us.
To simplify the basic process, a plan summary is automatically generated.
You can use this to do the basic setup and then check the detailed plan to make sure you're not missing anything.

![PlanSummary-1](https://github.com/user-attachments/assets/5c43d651-36cc-4e50-bf86-a58df12df687)
![PlanSummary-2](https://github.com/user-attachments/assets/7a0cb88f-a4c1-4b0f-817f-cd60dc8379f5)

## Announcement Slides

Let's start by adding slides for the announcements.
This includes the announcement slides for the MC hosts as well as the rotating announcements shown at the beginning and end of the service.

1. Download the announcement slides from Planning Center Online. The list of all files for today's service can be found by going to today's plan in Planning Center Online and scrolling down to the "Plan Files" list at the bottom left. Please put them all in the `ProPresenter Assets` directory.
    > :bulb: NOTE
    >
    > The downloads normally happen automatically!
    > Just check the `ProPresenter Assets` directory.

    <details><summary>:camera: $${\color{SpringGreen} \textnormal{Show Images}}$$</summary>
        <img src="https://github.com/user-attachments/assets/738e2584-7804-4807-b720-a3919b7d7bae" />
        <img src="https://github.com/user-attachments/assets/66136570-4249-4414-8a4a-3a4b49c6b0a1" />
    </details>

2. Drag and drop the slides into ProPresenter, *between* two existing slides.
    <details><summary>:camera: $${\color{SpringGreen} \textnormal{Show Images}}$$</summary>
        <img src="https://github.com/user-attachments/assets/7b45c5a4-04ac-4849-9a50-b1446800921d" />
    </details>

3. Add the "No NDI" look to all the announcement slides.
    - For a small number of slides, you can drag the look from the "Macros" pane at the bottom right-hand corner of the app.
    - If there are many slides, you can apply the look to all of them at once by selecting them all, right-clicking, and then clicking Add Action > Macro > No NDI. 

    <details><summary>:camera: $${\color{SpringGreen} \textnormal{Show Images}}$$</summary>
        <img src="https://github.com/user-attachments/assets/acf8604d-bf37-4284-ba59-abc5da832d3e" />
    </details>

4. The rotating announcements shown at the beginning and end of the service work similarly, except that we also want to set a timer so that ProPresenter automatically cycles through them. Select all the slides, right-click, and click on "Go to Next Timer..." Set the delay to eight seconds for slides with a QR code and five seconds for slides without a QR code.
    <details><summary>:camera: $${\color{SpringGreen} \textnormal{Show Images}}$$</summary>
        <img src="https://github.com/user-attachments/assets/09e50709-e93f-4271-b46a-22bc96311c9d" />
        <img src="https://github.com/user-attachments/assets/83fc71a6-e545-4c20-ae25-fad222bc5052" />
    </details>

5. We also need to ensure that ProPresenter cycles back to the beginning once it reaches the end of the rotating announcements list. Select *only* the last slide you want to show, right-click, select "Go to Next Timer," and check the checkbox that says "Loop to Beginning."

> :warning: IMPORTANT :warning:
>
> Make sure the MC host announcement slides don't have a timer!
> Otherwise, ProPresenter will automatically advance to the next slide while the hosts are still talking.

## Videos

Videos should be downloaded and placed in the `ProPresenter Assets` directory, similarly to the announcements.
However, to import a video into ProPresenter you must drag it directly into the playlist (at the bottom left-hand corner of the app).
The video will be its own presentation.

<details><summary>:camera: $${\color{SpringGreen} \textnormal{Show Images}}$$</summary>
    <img src="https://github.com/user-attachments/assets/aa8a4864-4f00-4434-8c5a-2b94bb823327" />
</details>

## Songs

Next, let's add lyrics for each song.

1. Find the song you want to import. Ideally you'll be given a "CCLI number," which uniquely identifies a song (it turns out that there are many songs with the same title!). If you don't have the CCLI number you can use the title instead, but be careful to import the right song.
    <details><summary>:camera: $${\color{SpringGreen} \textnormal{Show Images}}$$</summary>
        <img src="https://github.com/user-attachments/assets/762d11f9-ac92-46cd-82fd-eeda49d7efed" />
        <img src="https://github.com/user-attachments/assets/0f248c30-a90d-41c2-b29d-e82e2f65bd01" />
    </details>

2. Click on the "Search" button at the top left-hand corner of ProPresenter and paste the CCLI number.
    > :warning: Do not press ENTER, just give the app a few seconds to search.
    1. First, search in our libraries if the song has already been imported (the first button). If you find it:
        1. Choose the version from the library "ProPresenter 7 Media."
        2. Click "Add to Playlist."
        3. In the playlist at the left-hand side of the app, drag the newly-imported song to the right place.

        <details><summary>:camera: $${\color{SpringGreen} \textnormal{Show Images}}$$</summary>
            <img src="https://github.com/user-attachments/assets/15d2fdca-7f7e-49d1-831a-d99a7bdb8e4b" />
        </details>

    2. If the song is not in our libraries, search CCLI for it instead (the second button).
        1. Click "Import."

            <details><summary>:camera: $${\color{SpringGreen} \textnormal{Show Images}}$$</summary>
                <img src="https://github.com/user-attachments/assets/05e3c941-817a-4dfa-8fbd-3c5143b700e3" />
            </details>

        2. Use the following settings and then click "Import."
            - 2 delimiters (i.e., 2 lines) per slide.
            - Library "ProPresenter 7 Media"
            - Playlist: "Sunday Gathering"

            <details><summary>:camera: $${\color{SpringGreen} \textnormal{Show Images}}$$</summary>
                <img src=https://github.com/user-attachments/assets/0cb5ff8b-5b2d-4170-a796-6a5e921e4975"" />
            </details>

        3. In the playlist at the left-hand side of the app, drag the newly-imported song to the right place.

        4. Add a background slide by clicking the "Media" button at the top right-hand corner of the app, dragging the background you want into the presentation, and closing the "Media" tab.
            <details><summary>:camera: $${\color{SpringGreen} \textnormal{Show Images}}$$</summary>
                <img src="https://github.com/user-attachments/assets/21e008d0-50ae-4651-b9c1-cfe123dbdfb9" />
            </details>

        5. Add the "No NDI" look to the background slide.
        6. Add the "Lyrics" look to every other slide by selecting them, right-clicking, and clicking Add Action > Macro > Lyrics Look.

            <details><summary>:camera: $${\color{SpringGreen} \textnormal{Show Images}}$$</summary>
                <img src="https://github.com/user-attachments/assets/9d1acc0c-8f52-4096-8c80-251ad76820a6" />
            </details>

Once you're done, the song should look something like this.
Notice how every lyrics slide has two lines of text and the green "Lyrics" look.
Also notice how the background slide has the "No NDI" look (it's hard to see, but it's there).
<img src="https://github.com/user-attachments/assets/67fa4bd3-f93a-40f9-84cb-2e45860c0101" />

## Sermon Notes

Finally, let's make slides for the sermon notes.

1. Copy the notes.
    <details><summary>:camera: $${\color{SpringGreen} \textnormal{Show Images}}$$</summary>
        <img src="https://github.com/user-attachments/assets/762d11f9-ac92-46cd-82fd-eeda49d7efed" />
        <img src="https://github.com/user-attachments/assets/0adbd546-5c6c-46fd-9d63-5599feeeac0b" />
    </details>

2. In ProPresenter, at the top left-hand corner, click File > Import > Text From Clipboard.
    <details><summary>:camera: $${\color{SpringGreen} \textnormal{Show Images}}$$</summary>
        <img src="https://github.com/user-attachments/assets/9ce27103-e39e-4c49-8082-3aef36818947" />
    </details>

3. Use the following settings and then click "Import."
    - One delimiter (i.e., one line) per slide.
    - Library: ProPresenter 7 Media
    - Playlist: Sunday Gathering

    <details><summary>:camera: $${\color{SpringGreen} \textnormal{Show Images}}$$</summary>
        <img src="https://github.com/user-attachments/assets/8d321e81-2a72-44f9-b175-dbc257c1b1ce" />
    </details>

4. Add the "Message" look to each slide. Select all the slides, right-click, and click Add Action > Macro > Message Look.
    <details><summary>:camera: $${\color{SpringGreen} \textnormal{Show Images}}$$</summary>
        <img src="https://github.com/user-attachments/assets/89342df9-ef8d-4220-bf62-56c904dd0720" />
    </details>

5. Replace the Bible verse numbers with the verses:
    1. Go to the "Bible" tab.
    2. Select the translation (NLT, NIV, etc.).
    3. Type in the verse number.
    4. Select all the slides, right-click, and click "Copy."
        <details><summary>:camera: $${\color{SpringGreen} \textnormal{Show Images}}$$</summary>
            <img src="https://github.com/user-attachments/assets/9f611e44-ad71-456b-9cf4-ab6cd3ca6b80" />
        </details>
    5. Paste the slides you copied onto the verse number.
        <details><summary>:camera: $${\color{SpringGreen} \textnormal{Show Images}}$$</summary>
            <img src="https://github.com/user-attachments/assets/e0cc18a9-9b21-4eeb-9915-56e888a67491" />
        </details>
    6. Delete the slide with the verse number.
        <details><summary>:camera: $${\color{SpringGreen} \textnormal{Show Images}}$$</summary>
            <img src="https://github.com/user-attachments/assets/e4596c1f-4be6-45c1-9446-69c95021cc60" />
        </details>
    7. Add the "Scripture" look to the verse slides. Select the slides, right-click, and click Add Action > Macro > Scripture Look.
        <details><summary>:camera: $${\color{SpringGreen} \textnormal{Show Images}}$$</summary>
            <img src="https://github.com/user-attachments/assets/3b2f176d-1408-494a-81af-279fafd32298" />
        </details>
    8. In some cases, verses take multiple lines (especially psalms!). If this is the case, remove the line breaks so that the verse stays on one line. The easiest way to do this is via the "Reflow" tab.
        <details><summary>:camera: $${\color{SpringGreen} \textnormal{Show Images}}$$</summary>
            <img src="https://github.com/user-attachments/assets/786dfd7b-127d-4398-8951-7d48cffe6959" />
        </details>

## Extras

### Visuals Notes

There will occasionally be notes for us on Planning Center Online, for example, asking for changes to the lyrics.
Scan through the plan while looking at the "VISUALS" column.
![VisualsNotes](https://github.com/user-attachments/assets/021de3c6-29e0-466c-b8ec-ac662a441c60)

### Automations

There are some scripts to automatically download announcements, generate a plan summary, and so on.
These should all run automatically when the computer starts.
In case you need to re-run one of them (e.g., to get the up-to-date plan summary), simply go to the desktop and double-click the corresponding shortcut (in the upper right-hand corner).

![Scripts](https://github.com/user-attachments/assets/3d595c50-1c13-4f4f-80af-2f897b8afe39)