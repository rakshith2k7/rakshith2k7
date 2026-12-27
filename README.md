![Rakshith H S | AI and machine learning student and web developer](./banner.svg)

**ನಮಸ್ಕಾರ! I’m Rakshith.** I build web apps with **Java** and **JavaScript**. I speak **Kannada, English and Hindi**.

Two everyday questions on campus inspired my projects. What should I listen to while I study? Is my lunch ready yet?

## Education

**Bachelor of Engineering (B.E.) in Artificial Intelligence and Machine Learning**  
Sapthagiri NPS University, Bengaluru · In progress

My coursework includes **data structures**, **object-oriented programming**, **database management systems** and **computer organisation**. I applied object-oriented design in VibeSync by separating mood detection and music search into two Java services.

## [VibeSync](https://github.com/rakshith2k7/vibesync) · Mood-based playlists

The night before an exam and the walk home afterwards call for different playlists. Here’s how one word changes the result in VibeSync.

| What I type | Detected mood | Music |
| --- | --- | --- |
| Exam preparation | `focus` | Study |
| Exam tomorrow | `stressed` | Calm |
| Exam over | `happy` | Upbeat |

VibeSync supports six languages, including Kannada, plus a mixed option. The Chrome extension suggests a mood based on the active tab. On GitHub, it suggests **Focus**.

<details>
<summary>How the Java service tells these phrases apart</summary>

The Java code scores phrases and individual words separately. In “exam preparation”, the full phrase gives **Focus** five points. The keyword “exam” gives **Stressed** two. Focus wins.

Send this JSON to the Spring Boot endpoint `POST /api/detect-mood` to get the mood and the words behind the match.

```json
{"situation": "exam preparation"}
```

</details>

[Java mood logic](https://github.com/rakshith2k7/vibesync/blob/main/java-backend/src/main/java/com/vibesync/service/MoodAnalyzerService.java#L82-L132) · [REST API](https://github.com/rakshith2k7/vibesync/blob/main/java-backend/src/main/java/com/vibesync/controller/MoodController.java) · [Chrome extension](https://github.com/rakshith2k7/vibesync/tree/main/chrome-extension)

## CampusBite · Campus canteen ordering

I worked on the **student ordering screens and staff dashboard** for our team’s canteen app. My work included matching photos to menu items and designing a two-step order tracker. Students see `Preparing` after checkout and `Ready` when the kitchen marks the meal for pickup.

I’m exploring how the kitchen and ordering counter could stay in sync over the local network during an internet outage.

## What I’m practising

- **Java** · Implementing stacks and queues with arrays, converting infix expressions to postfix and tracing recursive calls.
- **Python** · Working with files, word counts and regular expressions. I’m planning a web-based password strength checker that explains its feedback.
- **SQL** · Using joins, subqueries and views. For example, I can use `GROUP BY` and `HAVING` to find menu items that sold more than 20 portions in a day.

---

**Got a playlist idea?** If you know two phrases that share a word but call for different music, [suggest a VibeSync test case](https://github.com/rakshith2k7/vibesync/issues/new).
