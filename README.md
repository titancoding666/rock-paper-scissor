# rock-paper-scissor
import random
import streamlit as st

# ─── Page Config ───────────────────────────────────────────────────────────────
st.set_page_config(
    page_title="Rock Paper Scissors",
    page_icon="✂️",
    layout="centered"
)

# ─── Custom CSS ────────────────────────────────────────────────────────────────
st.markdown("""
<style>
    @import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;700&display=swap');

    html, body, [class*="css"] {
        font-family: 'Space Grotesk', sans-serif;
    }

    .main {
        background-color: #0f0f0f;
    }

    /* Title */
    .game-title {
        text-align: center;
        font-size: 2.4rem;
        font-weight: 700;
        color: #ffffff;
        letter-spacing: -0.5px;
        margin-bottom: 0.2rem;
    }

    .game-subtitle {
        text-align: center;
        font-size: 0.95rem;
        color: #888;
        margin-bottom: 2rem;
    }

    /* Score Cards */
    .score-row {
        display: flex;
        justify-content: center;
        gap: 16px;
        margin-bottom: 2rem;
    }

    .score-card {
        background: #1a1a1a;
        border: 1px solid #2a2a2a;
        border-radius: 12px;
        padding: 14px 28px;
        text-align: center;
        min-width: 90px;
    }

    .score-label {
        font-size: 0.72rem;
        color: #666;
        text-transform: uppercase;
        letter-spacing: 0.08em;
        margin-bottom: 4px;
    }

    .score-num {
        font-size: 1.8rem;
        font-weight: 700;
        color: #fff;
    }

    .score-num.green { color: #4ade80; }
    .score-num.red   { color: #f87171; }
    .score-num.amber { color: #fbbf24; }

    /* Battle area */
    .battle-area {
        background: #141414;
        border: 1px solid #222;
        border-radius: 16px;
        padding: 1.5rem;
        text-align: center;
        margin-bottom: 1.5rem;
    }

    .battle-row {
        display: flex;
        justify-content: center;
        align-items: center;
        gap: 2rem;
        margin-bottom: 1rem;
    }

    .fighter {
        text-align: center;
    }

    .fighter-emoji {
        font-size: 3.5rem;
        display: block;
        margin-bottom: 6px;
        line-height: 1;
    }

    .fighter-name {
        font-size: 0.75rem;
        color: #666;
        text-transform: uppercase;
        letter-spacing: 0.06em;
    }

    .vs-badge {
        font-size: 1rem;
        font-weight: 700;
        color: #444;
    }

    /* Result banner */
    .result-win  { background: #052e16; border: 1px solid #166534; color: #4ade80; border-radius: 10px; padding: 0.8rem; font-size: 1.05rem; font-weight: 600; }
    .result-lose { background: #2d0a0a; border: 1px solid #991b1b; color: #f87171; border-radius: 10px; padding: 0.8rem; font-size: 1.05rem; font-weight: 600; }
    .result-tie  { background: #2d1f00; border: 1px solid #92400e; color: #fbbf24; border-radius: 10px; padding: 0.8rem; font-size: 1.05rem; font-weight: 600; }
    .result-idle { background: #1a1a1a; border: 1px solid #2a2a2a; color: #555; border-radius: 10px; padding: 0.8rem; font-size: 1rem; }

    /* History */
    .history-item {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 8px 0;
        border-bottom: 1px solid #1e1e1e;
        font-size: 0.88rem;
        color: #888;
    }

    .badge {
        font-size: 0.72rem;
        font-weight: 600;
        padding: 2px 10px;
        border-radius: 99px;
        text-transform: uppercase;
        letter-spacing: 0.06em;
    }

    .badge-win  { background: #052e16; color: #4ade80; }
    .badge-lose { background: #2d0a0a; color: #f87171; }
    .badge-tie  { background: #2d1f00; color: #fbbf24; }

    /* Streamlit button overrides */
    .stButton > button {
        background: #1a1a1a !important;
        color: #fff !important;
        border: 1px solid #333 !important;
        border-radius: 12px !important;
        font-family: 'Space Grotesk', sans-serif !important;
        font-size: 2rem !important;
        height: 80px !important;
        width: 100% !important;
        transition: all 0.15s !important;
    }

    .stButton > button:hover {
        background: #252525 !important;
        border-color: #555 !important;
        transform: scale(1.04) !important;
    }

    .reset-btn > button {
        font-size: 0.9rem !important;
        height: 44px !important;
        color: #888 !important;
        border-color: #222 !important;
    }

    section[data-testid="stSidebar"] { display: none; }
    #MainMenu, footer, header { visibility: hidden; }
</style>
""", unsafe_allow_html=True)


# ─── Session State ─────────────────────────────────────────────────────────────
def init_state():
    defaults = {
        "wins": 0, "losses": 0, "ties": 0,
        "tries": 0, "history": [],
        "user_pick": None, "comp_pick": None, "result": None
    }
    for k, v in defaults.items():
        if k not in st.session_state:
            st.session_state[k] = v

init_state()

CHOICES = ["🪨", "📃", "✂️"]
NAMES   = {"🪨": "Rock", "📃": "Paper", "✂️": "Scissors"}

def get_result(user, comp):
    if user == comp:
        return "tie"
    wins_against = {"🪨": "✂️", "✂️": "📃", "📃": "🪨"}
    return "win" if wins_against[user] == comp else "lose"

def play(user):
    comp = random.choice(CHOICES)
    result = get_result(user, comp)
    st.session_state.tries += 1
    st.session_state.user_pick = user
    st.session_state.comp_pick = comp
    st.session_state.result = result
    if result == "win":   st.session_state.wins += 1
    elif result == "lose": st.session_state.losses += 1
    else:                  st.session_state.ties += 1
    st.session_state.history.insert(0, {
        "round": st.session_state.tries,
        "user": user, "comp": comp, "result": result
    })
    if len(st.session_state.history) > 6:
        st.session_state.history.pop()

def reset():
    for k in ["wins","losses","ties","tries","history","user_pick","comp_pick","result"]:
        del st.session_state[k]
    init_state()


# ─── UI ────────────────────────────────────────────────────────────────────────
st.markdown('<div class="game-title">Rock · Paper · Scissors</div>', unsafe_allow_html=True)
st.markdown('<div class="game-subtitle">Pick your move. Beat the machine.</div>', unsafe_allow_html=True)

# Score row
st.markdown(f"""
<div class="score-row">
  <div class="score-card">
    <div class="score-label">Wins</div>
    <div class="score-num green">{st.session_state.wins}</div>
  </div>
  <div class="score-card">
    <div class="score-label">Ties</div>
    <div class="score-num amber">{st.session_state.ties}</div>
  </div>
  <div class="score-card">
    <div class="score-label">Losses</div>
    <div class="score-num red">{st.session_state.losses}</div>
  </div>
  <div class="score-card">
    <div class="score-label">Rounds</div>
    <div class="score-num">{st.session_state.tries}</div>
  </div>
</div>
""", unsafe_allow_html=True)

# Battle area
u = st.session_state.user_pick or "❓"
c = st.session_state.comp_pick or "❓"
r = st.session_state.result

if r == "win":
    banner = f'<div class="result-win">🎉 You win this round!</div>'
elif r == "lose":
    banner = f'<div class="result-lose">💀 Computer wins this round!</div>'
elif r == "tie":
    banner = f'<div class="result-tie">🤝 It\'s a tie!</div>'
else:
    banner = f'<div class="result-idle">Choose your weapon below ↓</div>'

st.markdown(f"""
<div class="battle-area">
  <div class="battle-row">
    <div class="fighter">
      <span class="fighter-emoji">{u}</span>
      <span class="fighter-name">You</span>
    </div>
    <div class="vs-badge">VS</div>
    <div class="fighter">
      <span class="fighter-emoji">{c}</span>
      <span class="fighter-name">Computer</span>
    </div>
  </div>
  {banner}
</div>
""", unsafe_allow_html=True)

# Choice buttons
col1, col2, col3 = st.columns(3)
with col1:
    if st.button("🪨", key="rock"):    play("🪨"); st.rerun()
with col2:
    if st.button("📃", key="paper"):   play("📃"); st.rerun()
with col3:
    if st.button("✂️", key="scissors"): play("✂️"); st.rerun()

# Reset
st.markdown('<div class="reset-btn">', unsafe_allow_html=True)
if st.button("↺  Reset game", key="reset"):
    reset(); st.rerun()
st.markdown('</div>', unsafe_allow_html=True)

# History
if st.session_state.history:
    st.markdown("<br>", unsafe_allow_html=True)
    st.markdown("**Recent rounds**")
    for h in st.session_state.history:
        badge_class = f"badge-{h['result']}"
        badge_text  = h["result"].upper()
        st.markdown(f"""
        <div class="history-item">
          <span>Round {h['round']} &nbsp; {h['user']} vs {h['comp']}</span>
          <span class="badge {badge_class}">{badge_text}</span>
        </div>
        """, unsafe_allow_html=True)
