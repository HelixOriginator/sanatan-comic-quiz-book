# ⚡ SANATAN COMIC QUIZ BOOK ⚡

### 500+ Vedic Wisdom, Itihasa & Civilizational Trivia in Dark Mode Comic Reveals

An interactive knowledge-based quiz application dedicated to Sanatan Dharma, Vedic wisdom, Indian philosophy, ancient sciences, mathematics, Itihasa, and traditional temple architecture.

Built with a visually engaging dark-mode comic book interface, interactive multiple-choice questions, instant answer reveals, explanations, and score tracking.

---

## 🌟 Project Overview

**Sanatan Comic Quiz Book** transforms traditional knowledge learning into an engaging comic-book-style digital experience.

The application presents multiple-choice questions across different knowledge domains. Users can select answers, receive instant feedback, explore explanations, track their scores, and navigate through the quiz.

The interface combines modern web design with a comic-inspired visual identity to make learning more interactive and enjoyable.

## 🚀 Key Features

- **500+ Question Framework:** A quiz bank structured for 500 questions.
- **Five Knowledge Categories:** Explore different dimensions of Sanatan knowledge.
- **Interactive MCQ System:** Four multiple-choice options for each question.
- **Instant Answer Validation:** Correct and incorrect answers are visually highlighted.
- **Comic Speech Bubble Reveals:** Explanations appear in an animated speech bubble after answering.
- **Live Score Tracking:** Earn 10 points for each correctly answered question.
- **Category Filtering:** Select a specific knowledge category or explore all categories.
- **Random Question:** Jump to a randomly selected question.
- **Previous & Next Navigation:** Move between questions easily.
- **Responsive Interface:** Designed to work across desktop and mobile screens.
- **Dark Mode Comic Design:** A visually distinctive interface with neon accents and comic-inspired elements.
- **Zero-Configuration Deployment:** Suitable for GitHub Pages and Netlify.

## 📚 Knowledge Categories

The quiz covers five primary categories:

| No. | Category | Knowledge Domain |
|---|---|---|
| 1 | Vedas & Upanishads | Vedic literature, Upanishadic wisdom and spiritual knowledge |
| 2 | Epics & Bhagavad Gita | Ramayana, Mahabharata and Bhagavad Gita |
| 3 | Science & Mathematics | Ancient Indian mathematics, astronomy and traditional sciences |
| 4 | Darshanas & Philosophy | Hindu philosophical schools, epistemology and metaphysics |
| 5 | Symbols & Architecture | Sacred symbols, Vastu Shastra and temple architecture |

## 🎮 How to Play

1. Open the application in your web browser.
2. Select a knowledge category from the category dropdown.
3. Read the question displayed in the comic panel.
4. Choose one of the four available answers.
5. View the instant correct or incorrect feedback.
6. Read the explanation in the comic speech bubble.
7. Use the **NEXT** button to continue.
8. Use **PREVIOUS** to revisit earlier questions.
9. Use **RANDOM** to explore a random question.
10. Monitor your score in the statistics panel.

### Scoring System

- Correct answer: +10 points.
- Incorrect answer: 0 points.
- Each question can contribute points only once during the current session.

## 🛠️ Technology Stack

This project uses standard frontend web technologies without requiring a backend.

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling, animations and responsive layout |
| JavaScript (Vanilla JS) | Quiz logic, navigation, filtering and scoring |
| Google Fonts | Bangers and Outfit typography |

### External Fonts

The application uses:

- **Bangers:** Comic-inspired headings and buttons.
- **Outfit:** Modern, readable interface typography.

Google Fonts is required for loading these external typefaces.

## 📂 Project Structure

The basic project structure is:

```text
sanatan-comic-quiz-book/
│
├── index.html       # Main application
├── README.md        # Project documentation
│
└── assets/          # Optional images and additional resources
```

The current application is self-contained in `index.html`. No additional JavaScript or CSS files are required.

## ⚙️ Installation & Setup

No package installation, framework setup, or build process is required.

### Step 1: Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### Step 2: Open the Project Folder

```bash
cd sanatan-comic-quiz-book
```

### Step 3: Launch the Application

Open `index.html` directly in any modern web browser.

Alternatively, use Visual Studio Code with the Live Server extension.

## 🌐 Deployment

### Option 1: GitHub Pages

1. Upload `index.html` and `README.md` to your GitHub repository.
2. Open the repository's **Settings**.
3. Navigate to **Pages**.
4. Select **Deploy from a branch**.
5. Choose the `main` branch and `/ (root)` folder.
6. Save the configuration.
7. Access your published application using the generated GitHub Pages URL.

### Option 2: Netlify

1. Visit https://www.netlify.com/
2. Log in to your Netlify account.
3. Select **Add new site**.
4. Choose **Deploy manually**.
5. Drag and drop the project folder.
6. Netlify will publish the application and provide a live website URL.

## 🧠 Quiz Data Architecture

The quiz content is maintained in a JavaScript array named:

```javascript
const quizBank = [];
```

Each question follows this structure:

```javascript
{
    id: 1,
    category: "Vedas & Upanishads",

    question: "Your question goes here?",

    options: [
        "Option A",
        "Option B",
        "Option C",
        "Option D"
    ],

    answer: 1,

    explanation: "Detailed explanation goes here."
}
```

### Adding New Questions

To add new questions:

1. Open `index.html`.
2. Locate the `quizBank` array.
3. Add a new question object.
4. Assign a unique question ID.
5. Specify the correct answer using a zero-based index.
6. Include a meaningful explanation.
7. Save the file and refresh the browser.

**Important:** The current HTML contains 8 manually authored questions. Questions 9–500 are procedurally generated placeholder questions. Therefore, the application has a 500-question framework, but does not yet contain 500 individually researched and authored questions.

## 🎨 UI & Design Highlights

The visual identity is based on a futuristic comic-book aesthetic.

**Design characteristics:**

- Deep dark background.
- Neon cyan interactive elements.
- Golden yellow highlights.
- Pink comic accents.
- Bold comic typography.
- Heavy black comic borders and shadows.
- Animated answer reveal panels.
- Responsive multiple-choice layouts.

### Primary Colour Palette

| Colour | Hex Code | Usage |
|---|---|---|
| Dark Background | `#0d0e15` | Main background |
| Panel Background | `#161824` | Content panels |
| Card Background | `#1f2233` | Answer cards |
| Accent Gold | `#ffb703` | Primary highlights |
| Accent Cyan | `#00f0ff` | Interactive elements |
| Accent Pink | `#ff007f` | Comic highlights |
| Accent Green | `#00e676` | Correct answers |

## 🔮 Future Development Possibilities

Potential improvements for future versions include:

- Replacing generated placeholder questions with 500+ authentic, researched questions.
- Expanding the question bank with additional knowledge categories.
- Difficulty levels: Beginner, Intermediate and Advanced.
- Dedicated quiz completion and performance reports.
- Leaderboard and achievement system.
- Persistent score storage using browser local storage.
- Timer-based quiz challenges.
- Bookmark and revisit functionality.
- Search questions by keyword.
- Audio-based learning and pronunciation support.
- Multilingual support, including Hindi, Sanskrit and English.
- Progressive Web App (PWA) support.

## 📖 Knowledge & Research Foundation

The project is grounded in the research repositories of:

**The Helix Digital Ecosystem**

Conceptual focus:

- Sanatan Dharma
- Vedic literature
- Upanishadic philosophy
- Itihasa and Puranic traditions
- Bhagavad Gita
- Ancient Indian sciences
- Mathematics and astronomy
- Indian philosophical traditions
- Sacred architecture and symbolism

Explanations and historical or scientific claims should be independently reviewed against reliable primary and scholarly sources before publication.

## 📜 License

This project does not currently specify a formal open-source license.

If you intend to distribute, modify or commercially reuse this project, consider adding an appropriate license file.

## 👨‍💻 Project Credits

**Concept & Research Ecosystem:** The Helix Digital Ecosystem

**Created by:** Kallol Chakrabarti

**Project:** Sanatan Comic Quiz Book

**Platform:** HTML5, CSS3 & Vanilla JavaScript

**Deployment Compatibility:** GitHub Pages | Netlify

---

### ⚡ Explore Knowledge. Challenge Wisdom. Discover Sanatan Heritage.

*Making the exploration of Vedic wisdom, Indian philosophy, ancient sciences and civilizational knowledge more interactive, accessible and engaging.*

**SANATAN COMIC QUIZ BOOK | THE HELIX DIGITAL ECOSYSTEM**
