 🎬 Agentic AI Based Movie Ticket Booking Assistant

An AI-powered movie ticket booking assistant built using **Python, LangChain, Google Gemini, and Gradio**. The application uses an AI agent to interact with users, provide movie information, check available show timings, and assist with movie ticket bookings through natural language conversations.

 🚀 Project Overview

The Agentic AI Movie Ticket Booking Assistant simplifies the movie ticket booking process through an intelligent conversational interface.

Users can interact with the AI assistant to:
- View available movies.
- Check movie ticket prices.
- Explore available show timings.
- Book movie tickets through natural language conversations.
- Select ticket categories.
- Add snacks to their booking.

The AI agent understands user requests and invokes the appropriate functions to complete booking-related tasks.

 ✨ Features

- **AI-Powered Conversations:** Interact with the booking assistant using natural language.
- **Movie Listings:** View available movies and their ticket prices.
- **Show Timings:** Check available show schedules.
- **Ticket Booking:** Book tickets through conversational interaction.
- **Ticket Categories:** Silver, Gold, and Platinum options.
- **Snack Selection:** Option to include snacks with bookings.
- **Interactive UI:** User-friendly interface developed using Gradio.

 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | AI agent framework |
| Google Gemini | Large Language Model |
| Gradio | Interactive user interface |
| Google Colab | Development environment |

 🎥 Available Movies

| Movie | Ticket Price |
|---|---:|
| Leo | ₹150 |
| Jailer | ₹180 |
| Avengers | ₹200 |
| Interstellar | ₹170 |

 🕒 Show Timings

- 10:00 AM
- 1:00 PM
- 4:00 PM
- 7:00 PM

 🏗️ Project Architecture

1. **User Interface:** Users interact with the assistant through Gradio.
2. **AI Agent:** LangChain processes user requests and determines the required action.
3. **LLM:** Google Gemini understands natural language and generates responses.
4. **Tools:** Functions such as `view_movies()` and `book_ticket()` execute specific booking operations.
5. **Response:** The assistant returns booking information to the user.

 ⚙️ Installation and Setup

 1. Clone the Repository

```bash
git clone https://github.com/your-username/movie-ticket-booking-agent.git
```

 2. Navigate to the Project Directory

```bash
cd movie-ticket-booking-agent
```

 3. Install Dependencies

```bash
pip install langchain langchain-google-genai gradio
```

 4. Configure Google Gemini API Key

Get your API key from Google AI Studio:

https://aistudio.google.com/apikey

Configure your API key as an environment variable:

```python
import os
os.environ["GOOGLE_API_KEY"] = "YOUR_API_KEY"
```

 5. Run the Application

Open the project in Google Colab or run the Python application in your local environment.

 📂 Project Structure

```text
Movie-Ticket-Booking-Agent/
│
├── movie_ticket_booking.ipynb
├── README.md
└── requirements.txt
```

 🔮 Future Enhancements

- Real-time seat availability.
- Movie theatre selection.
- Online payment integration.
- Booking confirmation with unique booking ID.
- Database integration for storing booking details.
- User authentication and booking history.
- Integration with real-world movie ticket booking platforms.

 🎯 Project Objective

To develop an intelligent movie ticket booking assistant using Agentic AI concepts that can understand user requirements, make decisions, invoke appropriate tools, and simplify the ticket booking experience.

 👨‍💻 Author

**Tharneish K**

Computer Science and Engineering Student

LinkedIn: https://linkedin
