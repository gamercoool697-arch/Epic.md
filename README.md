# Epic.md

import random
import time

import streamlit as st

GRID_SIZE = 18
TICK_SECONDS = 0.28

st.set_page_config(page_title="Python Snake", page_icon="🐍", layout="centered")


def new_food(snake):
    while True:
        pos = (random.randint(0, GRID_SIZE - 1), random.randint(0, GRID_SIZE - 1))
        if pos not in snake:
            return pos


def init_state():
    st.session_state.snake = [(GRID_SIZE // 2, GRID_SIZE // 2)]
    st.session_state.direction = (1, 0)
    st.session_state.pending_direction = (1, 0)
    st.session_state.food = new_food(st.session_state.snake)
    st.session_state.game_over = False
    st.session_state.score = 0
    st.session_state.last_tick = time.time()


if "snake" not in st.session_state:
    init_state()


def set_direction(dx, dy):
    cur_dx, cur_dy = st.session_state.direction
    if (dx, dy) == (-cur_dx, -cur_dy):
        return
    st.session_state.pending_direction = (dx, dy)


def step():
    if st.session_state.game_over:
        return

    st.session_state.direction = st.session_state.pending_direction
    dx, dy = st.session_state.direction
    head_x, head_y = st.session_state.snake[0]
    new_head = (head_x + dx, head_y + dy)

    if (
        new_head[0] < 0
        or new_head[0] >= GRID_SIZE
        or new_head[1] < 0
        or new_head[1] >= GRID_SIZE
        or new_head in st.session_state.snake
    ):
        st.session_state.game_over = True
        return

    st.session_state.snake.insert(0, new_head)

    if new_head == st.session_state.food:
        st.session_state.score += 1
        st.session_state.food = new_food(st.session_state.snake)
    else:
        st.session_state.snake.pop()


st.title("🐍 Python Snake")
st.caption("Use the arrow buttons to steer. The board auto-advances every tick.")

col_score, col_reset = st.columns([3, 1])
with col_score:
    st.metric("Score", st.session_state.score)
with col_reset:
    if st.button("Restart", use_container_width=True):
        init_state()
        st.rerun()

if st.session_state.game_over:
    st.error(f"Game over! Final score: {st.session_state.score}")

_, up_col, _ = st.columns([1, 1, 1])
with up_col:
    st.button("⬆️ Up", use_container_width=True, on_click=set_direction, args=(0, -1))

left_col, down_col, right_col = st.columns([1, 1, 1])
