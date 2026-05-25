import streamlit as st
import sqlite3
import plotly.express as px
import random
import speech_recognition as sr
import pyttsx3
from deep_translator import GoogleTranslator

# =========================
# DATABASE INIT
# =========================
def init_db():
    conn = sqlite3.connect("skillcoach.db")
    cur = conn.cursor()
    cur.execute("""CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        username TEXT UNIQUE,
        password TEXT,
        email TEXT,
        interests TEXT,
        xp INTEGER DEFAULT 0,
        streak INTEGER DEFAULT 0
    )""")
    cur.execute("""CREATE TABLE IF NOT EXISTS notifications (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        title TEXT,
        link TEXT
    )""")
    conn.commit()
    conn.close()

init_db()

# =========================
# AUTH
# =========================
def signup():
    st.title("📝 Signup")
    username = st.text_input("Username")
    email = st.text_input("Email")
    password = st.text_input("Password", type="password")
    if st.button("Signup"):
        conn = sqlite3.connect("skillcoach.db")
        cur = conn.cursor()
        try:
            cur.execute("INSERT INTO users (username,email,password) VALUES (?,?,?)",(username,email,password))
            conn.commit()
            st.success("Account created! Please login.")
        except:
            st.error("Username exists")
        conn.close()

def login():
    st.title("🔐 Login")
    username = st.text_input("Username")
    password = st.text_input("Password", type="password")
    if st.button("Login"):
        conn = sqlite3.connect("skillcoach.db")
        cur = conn.cursor()
        cur.execute("SELECT * FROM users WHERE username=? AND password=?",(username,password))
        user = cur.fetchone()
        conn.close()
        if user:
            st.session_state["user"] = user[0]
            st.success("Login successful!")
        else:
            st.error("Invalid credentials")

# =========================
# INTEREST DISCOVERY
# =========================
def discover_interests():
    st.title("🎯 Discover Your Interests")
    st.write("Answer a few quick questions:")
    q1 = st.selectbox("Do you enjoy problem-solving?",["Yes","No"])
    q2 = st.selectbox("Do you like design/creativity?",["Yes","No"])
    q3 = st.selectbox("Do you prefer working with data?",["Yes","No"])
    if st.button("Suggest Interests"):
        if q1=="Yes" and q3=="Yes":
            st.success("You might enjoy Data Science or AI!")
        elif q2=="Yes":
            st.success("You might enjoy Web Development or UI/UX Design!")
        else:
            st.success("You might enjoy Cybersecurity or App Development!")

# =========================
# INTERNET CONTENT FETCH (Mock)
# =========================
def fetch_content(interest):
    st.title(f"🌐 Latest Content on {interest}")
    st.info(f"Fetching fresh articles and tutorials about {interest}...")
    # Mock results
    st.write("- Google Article: 'Getting started with " + interest + "'")
    st.write("- YouTube Tutorial: 'Learn " + interest + " basics'")
    st.write("- Blog: 'Top 10 tips for " + interest + "'")

# =========================
# QUIZ ENGINE
# =========================
def quiz_section():
    st.title("🧩 Daily Quiz")
    questions = [
        {"q":"What is Python used for?","a":"Programming"},
        {"q":"What does HTML stand for?","a":"HyperText Markup Language"}
    ]
    q = random.choice(questions)
    ans = st.text_input(q["q"])
    if st.button("Submit Answer"):
        if ans.lower()==q["a"].lower():
            st.success("Correct!")
        else:
            st.error("Try again!")

# =========================
# DASHBOARD
# =========================
def dashboard():
    st.title("📊 Progress Dashboard")
    conn = sqlite3.connect("skillcoach.db")
    cur = conn.cursor()
    cur.execute("SELECT xp, streak FROM users WHERE id=?",(st.session_state["user"],))
    result = cur.fetchone()
    conn.close()
    xp, streak = result if result else (0,0)
    st.metric("XP Points", xp)
    st.metric("Streak", streak)
    data = {"Week":["1","2","3"], "Hours":[5,7,10]}
    fig = px.line(data, x="Week", y="Hours", title="Learning Hours")
    st.plotly_chart(fig)

# =========================
# NOTIFICATIONS
# =========================
def notifications():
    st.title("🔔 Notifications")
    st.write("Upcoming Hackathons & Courses:")
    st.success("Google AI Hackathon – June 2026")
    st.success("Microsoft Learn Challenge – July 2026")
    st.success("OpenAI Bootcamp – August 2026")

# =========================
# CHATBOT (Text + Voice + Multilingual)
# =========================
def chatbot():
    st.title("🤖 AI Mentor Chatbot")
    lang = st.selectbox("Choose language",["en","hi","es","fr"])
    query = st.text_input("Ask me anything")
    if st.button("Ask"):
        translated = GoogleTranslator(source="auto", target=lang).translate(query)
        st.write(f"AI Mentor ({lang}): {translated}")
    if st.button("🎙️ Speak"):
        recognizer = sr.Recognizer()
        mic = sr.Microphone()
        with mic as source:
            st.info("Listening...")
            audio = recognizer.listen(source)
        try:
            text = recognizer.recognize_google(audio)
            st.write("You said:", text)
            engine = pyttsx3.init()
            engine.say("Great question! Keep learning.")
            engine.runAndWait()
        except:
            st.error("Voice recognition failed")

# =========================
# MAIN APP
# =========================
st.set_page_config(page_title="AI Skill Coach Pro", layout="wide")

menu = st.sidebar.selectbox("Menu",["Login","Signup","Discover Interests","Content","Quiz","Dashboard","Notifications","Chatbot"])

if menu=="Login":
    login()
elif menu=="Signup":
    signup()
elif menu=="Discover Interests":
    discover_interests()
elif menu=="Content":
    interest = st.text_input("Enter interest")
    if st.button("Fetch Content"):
        fetch_content(interest)
elif menu=="Quiz":
    quiz_section()
elif menu=="Dashboard":
    if "user" in st.session_state:
        dashboard()
    else:
        st.warning("Login first")
elif menu=="Notifications":
    notifications()
elif menu=="Chatbot":
    chatbot()
