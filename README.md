# 1419Rasul_GG
import math
import random
import tkinter as tk


ACCESSORIES = [
    {"id": "banana", "name": "Банан", "cost": 10, "icon": "🍌"},
    {"id": "bag", "name": "Бумажный пакет", "cost": 50, "icon": "🛍️"},
    {"id": "propeller", "name": "Пропеллерная кепка", "cost": 150, "icon": "🧢"},
    {"id": "hammer", "name": "Плюшевый молоток", "cost": 400, "icon": "🔨"},
    {"id": "jetpack", "name": "Игрушечный ранец", "cost": 1000, "icon": "🎒"},
    {"id": "crown", "name": "Корона из фольги", "cost": 3500, "icon": "👑"},
    {"id": "glasses", "name": "Тёмные очки", "cost": 10000, "icon": "🕶️"},
]

PROMO_CODES = {
    "BANAN10": {"trophies": 10, "desc": "+10 кубков (на Банан)"},
    "CODE5555": {"trophies": 15, "desc": "+15 кубков"},
    "FREEZE2026": {"trophies": 25, "desc": "+25 кубков"},
    "TURBO": {"cheat_speed": 1, "desc": "+1 уровень Скорости"},
}

MAX_HITS_TO_ELIMINATE = 3
MIN_BOTS = 0
MAX_BOTS = 100
WIDTH = 720
HEIGHT = 460


class FreezeTagApp:
    def __init__(self, root: tk.Tk):
        self.root = root
        self.root.title("ЗАМОРОЗКИ: Красные vs Синие")
        self.root.resizable(False, False)

        # Прогресс и настройки
        self.trophies = 0
        self.player_team = "red"
        self.online_mode = True
        self.is_host = True
        self.room_code = "5555"
        self.red_bots_count = 3
        self.blue_bots_count = 3
        self.owned_accessories = set()
        self.equipped_accessory = None
        self.cheats = {"power": 1, "speed": 1, "acc": 1}
        self.used_promos = set()

        # Состояние экрана и матча
        self.screen = "home"  # "home" | "game"
        self.time_left = 30.0
        self.match_running = False
        self.last_result = "Готов к матчу! Победа приносит +2 кубка."
        self.entities = []
        self.pressed_keys = set()

        # Контейнеры экранов
        self.home_frame = tk.Frame(self.root, bg="#0f1420", padx=18, pady=14)
        self.game_frame = tk.Frame(self.root, bg="#0f1420", padx=14, pady=12)

        self._build_home_screen()
        self._build_game_screen()
        self._bind_events()

        self.show_home()
        self._tick()

    def _build_home_screen(self):
        top = tk.Frame(self.home_frame, bg="#182032", padx=16, pady=10)
        top.pack(fill="x", pady=(0, 12))

        title_box = tk.Frame(top, bg="#182032")
        title_box.pack(side="left")
        tk.Label(
            title_box,
            text="❄️ ЗАМОРОЗКИ: КРАСНЫЕ VS СИНИЕ",
            bg="#182032",
            fg="#f8fafc",
            font=("Arial", 16, "bold"),
        ).pack(anchor="w")
        tk.Label(
            title_box,
            text="3 касания — вылет! Боты 0–100 для каждой команды, полоска прогресса",
            bg="#182032",
            fg="#94a3b8",
            font=("Arial", 10),
        ).pack(anchor="w")

        self.home_trophies_lbl = tk.Label(
            top,
            text="🏆 0 кубков",
            bg="#26324d",
            fg="#ffd166",
            font=("Arial", 13, "bold"),
            padx=14,
            pady=6,
        )
        self.home_trophies_lbl.pack(side="right")

        columns = tk.Frame(self.home_frame, bg="#0f1420")
        columns.pack(fill="both", expand=True)

        left_col = tk.Frame(columns, bg="#182032", padx=16, pady=12)
        left_col.pack(side="left", fill="both", expand=True, padx=(0, 8))

        right_col = tk.Frame(columns, bg="#182032", padx=16, pady=12, width=360)
        right_col.pack(side="right", fill="y", padx=(8, 0))

        # --- Левая колонка ---
        tk.Label(left_col, text="1. ВЫБЕРИ СТОРОНУ", bg="#182032", fg="#93c5fd", font=("Arial", 11, "bold")).pack(anchor="w")
        side_row = tk.Frame(left_col, bg="#182032")
        side_row.pack(fill="x", pady=(4, 8))

        self.btn_pick_red = tk.Button(
            side_row,
            text="🔴 КРАСНЫЕ (Ловят)",
            command=lambda: self.select_team("red"),
            bg="#dc2626",
            fg="white",
            font=("Arial", 10, "bold"),
            relief="flat",
            pady=7,
        )
        self.btn_pick_red.pack(side="left", fill="x", expand=True, padx=(0, 6))

        self.btn_pick_blue = tk.Button(
            side_row,
            text="🔵 СИНИЕ (Бегут)",
            command=lambda: self.select_team("blue"),
            bg="#26324d",
            fg="white",
            font=("Arial", 10, "bold"),
            relief="flat",
            pady=7,
        )
        self.btn_pick_blue.pack(side="left", fill="x", expand=True, padx=(6, 0))

        # Выбор числа ботов (0..100) для красных и синих
        bots_grid = tk.Frame(left_col, bg="#182032")
        bots_grid.pack(fill="x", pady=(0, 8))

        red_bots_box = tk.Frame(bots_grid, bg="#101624", padx=8, pady=6)
        red_bots_box.pack(side="left", fill="x", expand=True, padx=(0, 4))
        tk.Label(red_bots_box, text="🔴 Ботов красных (0–100):", bg="#101624", fg="#fca5a5", font=("Arial", 9, "bold")).pack(anchor="w")
        red_ctrl = tk.Frame(red_bots_box, bg="#101624")
        red_ctrl.pack(fill="x", pady=(3, 0))
        tk.Button(red_ctrl, text="-", command=lambda: self.change_team_bots("red", -5), bg="#26324d", fg="white", relief="flat", width=3).pack(side="left", padx=(0, 2))
        self.red_bots_entry = tk.Entry(red_ctrl, width=4, bg="#0f172a", fg="#fca5a5", insertbackground="#fca5a5", font=("Arial", 10, "bold"), justify="center", relief="flat")
        self.red_bots_entry.insert(0, str(self.red_bots_count))
        self.red_bots_entry.pack(side="left", padx=2)
        self.red_bots_entry.bind("<FocusOut>", lambda _e: self.apply_bot_entries())
        self.red_bots_entry.bind("<Return>", lambda _e: self.apply_bot_entries())
        tk.Button(red_ctrl, text="+", command=lambda: self.change_team_bots("red", 5), bg="#26324d", fg="white", relief="flat", width=3).pack(side="left", padx=(2, 0))

        blue_bots_box = tk.Frame(bots_grid, bg="#101624", padx=8, pady=6)
        blue_bots_box.pack(side="left", fill="x", expand=True, padx=(4, 0))
        tk.Label(blue_bots_box, text="🔵 Ботов синих (0–100):", bg="#101624", fg="#93c5fd", font=("Arial", 9, "bold")).pack(anchor="w")
        blue_ctrl = tk.Frame(blue_bots_box, bg="#101624")
        blue_ctrl.pack(fill="x", pady=(3, 0))
        tk.Button(blue_ctrl, text="-", command=lambda: self.change_team_bots("blue", -5), bg="#26324d", fg="white", relief="flat", width=3).pack(side="left", padx=(0, 2))
        self.blue_bots_entry = tk.Entry(blue_ctrl, width=4, bg="#0f172a", fg="#93c5fd", insertbackground="#93c5fd", font=("Arial", 10, "bold"), justify="center", relief="flat")
        self.blue_bots_entry.insert(0, str(self.blue_bots_count))
        self.blue_bots_entry.pack(side="left", padx=2)
        self.blue_bots_entry.bind("<FocusOut>", lambda _e: self.apply_bot_entries())
        self.blue_bots_entry.bind("<Return>", lambda _e: self.apply_bot_entries())
        tk.Button(blue_ctrl, text="+", command=lambda: self.change_team_bots("blue", 5), bg="#26324d", fg="white", relief="flat", width=3).pack(side="left", padx=(2, 0))

        tk.Label(left_col, text="2. СВОЙ ХОСТ И ОНЛАЙН ПО 4-ЗНАЧНОМУ КОДУ", bg="#182032", fg="#93c5fd", font=("Arial", 11, "bold")).pack(anchor="w")

        code_row = tk.Frame(left_col, bg="#182032")
        code_row.pack(fill="x", pady=(4, 4))

        tk.Label(code_row, text="Код:", bg="#182032", fg="#e2e8f0", font=("Arial", 10, "bold")).pack(side="left", padx=(0, 4))

        self.code_entry = tk.Entry(
            code_row,
            width=6,
            bg="#0f172a",
            fg="#fde047",
            insertbackground="#fde047",
            font=("Arial", 11, "bold"),
            justify="center",
            relief="flat",
        )
        self.code_entry.insert(0, self.room_code)
        self.code_entry.pack(side="left", padx=(0, 6), ipady=2)

        tk.Button(
            code_row,
            text="Создать хост",
            command=self.create_host,
            bg="#7c3aed",
            fg="white",
            font=("Arial", 9, "bold"),
            relief="flat",
            padx=8,
            pady=3,
        ).pack(side="left", padx=(0, 6))

        tk.Button(
            code_row,
            text="Войти по коду",
            command=self.join_by_code,
            bg="#16a34a",
            fg="white",
            font=("Arial", 9, "bold"),
            relief="flat",
            padx=8,
            pady=3,
        ).pack(side="left", padx=(0, 6))

        tk.Button(
            code_row,
            text="5555",
            command=lambda: self.set_quick_code("5555"),
            bg="#334155",
            fg="white",
            font=("Arial", 9, "bold"),
            relief="flat",
            padx=6,
            pady=3,
        ).pack(side="left")

        online_row = tk.Frame(left_col, bg="#182032")
        online_row.pack(fill="x", pady=(4, 4))

        self.btn_online = tk.Button(
            online_row,
            text="🌐 Онлайн: ВКЛ",
            command=self.toggle_online,
            bg="#2563eb",
            fg="white",
            font=("Arial", 9, "bold"),
            relief="flat",
            padx=8,
            pady=3,
        )
        self.btn_online.pack(side="left", padx=(0, 10))

        self.code_feedback_lbl = tk.Label(
            left_col,
            text="Ты — хост онлайн-комнаты по коду: 5555",
            bg="#182032",
            fg="#c4b5fd",
            font=("Arial", 9, "bold"),
            anchor="w",
        )
        self.code_feedback_lbl.pack(fill="x", pady=(2, 4))

        self.lobby_box = tk.Label(
            left_col,
            text="",
            bg="#101624",
            fg="#cbd5e1",
            font=("Arial", 9),
            justify="left",
            anchor="w",
            padx=10,
            pady=6,
        )
        self.lobby_box.pack(fill="x", pady=(0, 8))

        tk.Label(left_col, text="3. ПРОМОКОДЫ", bg="#182032", fg="#93c5fd", font=("Arial", 11, "bold")).pack(anchor="w")
        promo_row = tk.Frame(left_col, bg="#182032")
        promo_row.pack(fill="x", pady=(4, 2))

        self.promo_entry = tk.Entry(
            promo_row,
            width=14,
            bg="#0f172a",
            fg="#f8fafc",
            insertbackground="#f8fafc",
            font=("Arial", 10, "bold"),
            relief="flat",
        )
        self.promo_entry.insert(0, "BANAN10")
        self.promo_entry.pack(side="left", padx=(0, 6), ipady=3)

        tk.Button(
            promo_row,
            text="Активировать",
            command=self.redeem_promo,
            bg="#d97706",
            fg="white",
            font=("Arial", 9, "bold"),
            relief="flat",
            padx=10,
            pady=3,
        ).pack(side="left", padx=(0, 6))

        tk.Button(
            promo_row,
            text="FREEZE2026",
            command=lambda: self.quick_promo("FREEZE2026"),
            bg="#334155",
            fg="white",
            font=("Arial", 8, "bold"),
            relief="flat",
            padx=6,
            pady=4,
        ).pack(side="left")

        self.promo_feedback_lbl = tk.Label(
            left_col,
            text="Доступны коды: BANAN10, CODE5555, FREEZE2026, TURBO",
            bg="#182032",
            fg="#94a3b8",
            font=("Arial", 8),
            anchor="w",
        )
        self.promo_feedback_lbl.pack(fill="x", pady=(2, 8))

        self.btn_enter_game = tk.Button(
            left_col,
            text="▶ ВОЙТИ В ИГРУ (+2 КУБКА ЗА ПОБЕДУ)",
            command=self.enter_game,
            bg="#2563eb",
            fg="white",
            font=("Arial", 11, "bold"),
            relief="flat",
            pady=9,
        )
        self.btn_enter_game.pack(fill="x", pady=(0, 6))

        self.home_status_lbl = tk.Label(
            left_col,
            text=self.last_result,
            bg="#182032",
            fg="#fde047",
            font=("Arial", 9, "bold"),
            wraplength=360,
            justify="left",
        )
        self.home_status_lbl.pack(anchor="w")

        # --- Правая колонка ---
        tk.Label(right_col, text="⚡ ЧИТ-КОДЫ (УЛУЧШЕНИЯ)", bg="#182032", fg="#93c5fd", font=("Arial", 11, "bold")).pack(anchor="w")

        self.home_cheat_rows = {}
        for key, label_txt in [("power", "Сила"), ("speed", "Скорость"), ("acc", "Точность")]:
            row = tk.Frame(right_col, bg="#182032")
            row.pack(fill="x", pady=2)
            lbl = tk.Label(row, text=f"{label_txt}: ур. 1", bg="#182032", fg="#f1f5f9", font=("Arial", 10))
            lbl.pack(side="left")
            btn = tk.Button(
                row,
                text="Улучшить (5)",
                command=lambda k=key: self.upgrade_cheat(k),
                bg="#26324d",
                fg="white",
                relief="flat",
                font=("Arial", 9),
                padx=8,
                pady=2,
            )
            btn.pack(side="right")
            self.home_cheat_rows[key] = (lbl, btn, label_txt)

        tk.Label(right_col, text="🎒 МАГАЗИН АКСЕССУАРОВ", bg="#182032", fg="#93c5fd", font=("Arial", 11, "bold")).pack(anchor="w", pady=(12, 4))

        self.home_acc_buttons = {}
        for item in ACCESSORIES:
            row = tk.Frame(right_col, bg="#182032")
            row.pack(fill="x", pady=2)
            tk.Label(row, text=f"{item['icon']} {item['name']} — {item['cost']}", bg="#182032", fg="#e2e8f0", font=("Arial", 9)).pack(side="left")
            btn = tk.Button(
                row,
                text="Купить",
                command=lambda a=item: self.buy_or_equip(a),
                bg="#26324d",
                fg="white",
                relief="flat",
                font=("Arial", 9),
                width=9,
            )
            btn.pack(side="right")
            self.home_acc_buttons[item["id"]] = btn

        self._refresh_lobby_preview()

    def _build_game_screen(self):
        hud = tk.Frame(self.game_frame, bg="#182032", padx=12, pady=8)
        hud.pack(fill="x", pady=(0, 8))

        self.game_trophies_lbl = tk.Label(hud, text="🏆 0", bg="#182032", fg="#ffd166", font=("Arial", 11, "bold"))
        self.game_trophies_lbl.pack(side="left", padx=(0, 10))

        self.game_room_lbl = tk.Label(hud, text="👑 Хост: 5555", bg="#182032", fg="#c4b5fd", font=("Arial", 10, "bold"))
        self.game_room_lbl.pack(side="left", padx=(0, 10))

        self.game_timer_lbl = tk.Label(hud, text="⏱ 30.0с", bg="#182032", fg="#f8fafc", font=("Arial", 11, "bold"))
        self.game_timer_lbl.pack(side="left", padx=(0, 10))

        self.game_frozen_lbl = tk.Label(hud, text="❄️ 0/0 | 🚪 0", bg="#182032", fg="#7dd3fc", font=("Arial", 10, "bold"))
        self.game_frozen_lbl.pack(side="left", padx=(0, 10))

        self.game_banner_lbl = tk.Label(hud, text="", bg="#182032", fg="#fde047", font=("Arial", 9, "bold"))
        self.game_banner_lbl.pack(side="left")

        tk.Button(hud, text="Главный экран", command=self.show_home, bg="#26324d", fg="white", relief="flat", padx=10, pady=3).pack(side="right", padx=(6, 0))
        tk.Button(hud, text="Заново", command=self.start_match, bg="#2563eb", fg="white", relief="flat", padx=10, pady=3).pack(side="right")

        self.canvas = tk.Canvas(self.game_frame, width=WIDTH, height=HEIGHT, bg="#141b29", highlightthickness=2, highlightbackground="#2a3652")
        self.canvas.pack()

        tk.Label(
            self.game_frame,
            text="WASD / Стрелки — движение | 3 касания — вылет у обеих команд | Синие размораживают своих и бьют красных | Победа = +2 кубка",
            bg="#0f1420",
            fg="#94a3b8",
            font=("Arial", 9),
        ).pack(anchor="w", pady=(6, 0))

    def _bind_events(self):
        self.root.bind("<KeyPress>", self._on_key_press)
        self.root.bind("<KeyRelease>", self._on_key_release)

    def _on_key_press(self, event):
        if self.screen == "game":
            self.pressed_keys.add(event.keysym.lower())

    def _on_key_release(self, event):
        self.pressed_keys.discard(event.keysym.lower())

    def _clamp_bots(self, val: int) -> int:
        return max(MIN_BOTS, min(MAX_BOTS, val))

    def _sync_bot_entries(self):
        self.red_bots_entry.delete(0, tk.END)
        self.red_bots_entry.insert(0, str(self.red_bots_count))
        self.blue_bots_entry.delete(0, tk.END)
        self.blue_bots_entry.insert(0, str(self.blue_bots_count))

    def apply_bot_entries(self):
        try:
            r_val = int(self.red_bots_entry.get().strip())
        except ValueError:
            r_val = self.red_bots_count
        try:
            b_val = int(self.blue_bots_entry.get().strip())
        except ValueError:
            b_val = self.blue_bots_count

        self.red_bots_count = self._clamp_bots(r_val)
        self.blue_bots_count = self._clamp_bots(b_val)
        self._sync_bot_entries()
        self._refresh_lobby_preview()

    def change_team_bots(self, team: str, delta: int):
        self.apply_bot_entries()
        if team == "red":
            self.red_bots_count = self._clamp_bots(self.red_bots_count + delta)
        else:
            self.blue_bots_count = self._clamp_bots(self.blue_bots_count + delta)
        self._sync_bot_entries()
        self._refresh_lobby_preview()

    def create_host(self):
        typed = self.code_entry.get().strip()
        if len(typed) == 4 and typed.isdigit():
            new_code = typed
        else:
            new_code = f"{random.randint(1000, 9999)}"
            self.code_entry.delete(0, tk.END)
            self.code_entry.insert(0, new_code)

        self.room_code = new_code
        self.is_host = True
        self.online_mode = True
        self.btn_online.configure(text="🌐 Онлайн: ВКЛ", bg="#2563eb")
        self.code_feedback_lbl.configure(
            text=f"Ты создал свой хост! Код комнаты: {self.room_code}",
            fg="#c4b5fd",
        )
        self._refresh_lobby_preview()

    def quick_promo(self, code: str):
        self.promo_entry.delete(0, tk.END)
        self.promo_entry.insert(0, code)
        self.redeem_promo()

    def redeem_promo(self):
        code = self.promo_entry.get().strip().upper()
        if not code:
            self.promo_feedback_lbl.configure(text="Введите промокод", fg="#f87171")
            return
        if code in self.used_promos:
            self.promo_feedback_lbl.configure(text=f"Промокод {code} уже активирован!", fg="#fbbf24")
            return
        reward = PROMO_CODES.get(code)
        if not reward:
            self.promo_feedback_lbl.configure(text=f"Неверный промокод: {code}", fg="#f87171")
            return

        self.used_promos.add(code)
        if "trophies" in reward:
            self.trophies += reward["trophies"]
        if "cheat_speed" in reward:
            self.cheats["speed"] += reward["cheat_speed"]

        self.promo_feedback_lbl.configure(text=f"Активирован {code}: {reward['desc']}!", fg="#4ade80")
        self.refresh_all_ui()

    def set_quick_code(self, code: str):
        self.code_entry.delete(0, tk.END)
        self.code_entry.insert(0, code)
        self.join_by_code()

    def join_by_code(self):
        raw = self.code_entry.get().strip()
        if len(raw) == 4 and raw.isdigit():
            self.room_code = raw
            self.is_host = False
            self.online_mode = True
            self.btn_online.configure(text="🌐 Онлайн: ВКЛ", bg="#2563eb")
            self.code_feedback_lbl.configure(text=f"Подключено к комнате по коду: {self.room_code}", fg="#4ade80")
        else:
            self.code_feedback_lbl.configure(text="Ошибка: введите ровно 4 цифры (например, 5555)", fg="#f87171")
        self._refresh_lobby_preview()

    def _refresh_lobby_preview(self):
        role_str = "👑 ХОСТ" if self.is_host else "👤 Игрок"
        mode_str = f"ОНЛАЙН (код {self.room_code}) + БОТЫ" if self.online_mode else "ЛОКАЛЬНО / БОТЫ"
        team_ru = "КРАСНЫЕ" if self.player_team == "red" else "СИНИЕ"

        acc_str = "нет"
        if self.equipped_accessory:
            acc = next((a for a in ACCESSORIES if a["id"] == self.equipped_accessory), None)
            if acc:
                acc_str = f"{acc['icon']} {acc['name']}"

        self.lobby_box.configure(
            text=(
                f"{role_str}  |  {mode_str}  |  Сторона: {team_ru}  |  Аксессуар: {acc_str}\n"
                f"Комната [{self.room_code}]: ботов 🔴 {self.red_bots_count} / 🔵 {self.blue_bots_count} (0–100)"
            )
        )

    def select_team(self, team: str):
        self.player_team = team
        self.btn_pick_red.configure(bg="#dc2626" if team == "red" else "#26324d")
        self.btn_pick_blue.configure(bg="#2563eb" if team == "blue" else "#26324d")
        self._refresh_lobby_preview()

    def toggle_online(self):
        self.online_mode = not self.online_mode
        if self.online_mode:
            self.btn_online.configure(text="🌐 Онлайн: ВКЛ", bg="#2563eb")
            self.code_feedback_lbl.configure(text=f"Активен онлайн-код комнаты: {self.room_code}", fg="#4ade80")
        else:
            self.btn_online.configure(text="🌐 Онлайн: ВЫКЛ", bg="#475569")
            self.code_feedback_lbl.configure(text="Онлайн-режим выключен (игра с ботами)", fg="#cbd5e1")
        self._refresh_lobby_preview()

    def _cheat_cost(self, level: int) -> int:
        return level * 5

    def upgrade_cheat(self, key: str):
        cost = self._cheat_cost(self.cheats[key])
        if self.trophies >= cost:
            self.trophies -= cost
            self.cheats[key] += 1
            self.refresh_all_ui()

    def buy_or_equip(self, item: dict):
        acc_id = item["id"]
        if acc_id in self.owned_accessories:
            self.equipped_accessory = None if self.equipped_accessory == acc_id else acc_id
        elif self.trophies >= item["cost"]:
            self.trophies -= item["cost"]
            self.owned_accessories.add(acc_id)
            self.equipped_accessory = acc_id
        self._refresh_lobby_preview()
        self.refresh_all_ui()

    def _player_stats(self):
        speed = 3.3 + (self.cheats["speed"] - 1) * 0.55
        radius = 15.0 + (self.cheats["acc"] - 1) * 4.0
        power = 1.0 + (self.cheats["power"] - 1) * 0.45
        return speed, radius, power

    def show_home(self):
        self.screen = "home"
        self.match_running = False
        self.pressed_keys.clear()
        self.game_frame.pack_forget()
        self.home_frame.pack(fill="both", expand=True)
        self._sync_bot_entries()
        self._refresh_lobby_preview()
        self.refresh_all_ui()

    def enter_game(self):
        self.apply_bot_entries()
        if self.online_mode:
            raw = self.code_entry.get().strip()
            if len(raw) == 4 and raw.isdigit():
                self.room_code = raw
        self.screen = "game"
        self.pressed_keys.clear()
        self.home_frame.pack_forget()
        self.game_frame.pack(fill="both", expand=True)
        self.start_match()

    def _make_entity(self, name: str, team: str, is_player: bool, x: float, y: float):
        return {
            "name": name,
            "team": team,
            "is_player": is_player,
            "x": x,
            "y": y,
            "vx": 0.0,
            "vy": 0.0,
            "frozen": False,
            "eliminated": False,
            "hits": 0,
            "hit_cooldown": 0.0,
            "progress": 0.0,       # прогресс заморозки (для синих) или выбивания (для красных)
            "unfreeze_prog": 0.0,  # прогресс разморозки замороженного синего
        }

    def start_match(self):
        self.time_left = 30.0
        self.match_running = True
        if self.online_mode:
            mode_badge = f"👑 Хост: {self.room_code}" if self.is_host else f"🌐 Код: {self.room_code}"
        else:
            mode_badge = "🤖 Боты"
        self.game_room_lbl.configure(text=mode_badge)
        self.game_banner_lbl.configure(text="3 касания = вылет у всех! Победа = +2 кубка")
        self.entities = []

        self.entities.append(
            self._make_entity(
                name="Хост (Ты)" if self.is_host and self.online_mode else "Ты",
                team=self.player_team,
                is_player=True,
                x=WIDTH * 0.22 if self.player_team == "red" else WIDTH * 0.78,
                y=HEIGHT * 0.5,
            )
        )

        online_pool = [f"P1_{self.room_code}", f"P2_{self.room_code}", "Frost", "Flash"] if self.online_mode else []
        team_configs = [
            ("red", self.red_bots_count, 60.0, WIDTH * 0.45),
            ("blue", self.blue_bots_count, WIDTH * 0.55, WIDTH - 60.0),
        ]
        for team, count, x_min, x_max in team_configs:
            for i in range(count):
                if online_pool and i < 2:
                    name = online_pool.pop(0)
                else:
                    name = f"Бот {'К' if team == 'red' else 'С'}{i + 1}"
                self.entities.append(
                    self._make_entity(
                        name=name,
                        team=team,
                        is_player=False,
                        x=random.uniform(x_min, x_max),
                        y=random.uniform(45.0, HEIGHT - 45.0),
                    )
                )

        self.refresh_all_ui()

    def _update_bot(self, bot: dict):
        if bot["eliminated"]:
            bot["vx"], bot["vy"] = 0.0, 0.0
            return

        speed = 2.45 if bot["team"] == "red" else 2.75
        if bot["frozen"]:
            bot["vx"], bot["vy"] = 0.0, 0.0
            return

        if bot["team"] == "red":
            targets = [e for e in self.entities if e["team"] == "blue" and not e["frozen"] and not e["eliminated"]]
            if targets:
                nearest = min(targets, key=lambda t: math.hypot(t["x"] - bot["x"], t["y"] - bot["y"]))
                ang = math.atan2(nearest["y"] - bot["y"], nearest["x"] - bot["x"])
                bot["vx"], bot["vy"] = math.cos(ang) * speed, math.sin(ang) * speed
                return
        else:
            frozen_allies = [e for e in self.entities if e["team"] == "blue" and e["frozen"] and not e["eliminated"]]
            if frozen_allies:
                ally = min(frozen_allies, key=lambda a: math.hypot(a["x"] - bot["x"], a["y"] - bot["y"]))
                ang = math.atan2(ally["y"] - bot["y"], ally["x"] - bot["x"])
                bot["vx"], bot["vy"] = math.cos(ang) * speed, math.sin(ang) * speed
                return

            reds = [e for e in self.entities if e["team"] == "red" and not e["eliminated"]]
            if reds:
                nearest_red = min(reds, key=lambda r: math.hypot(r["x"] - bot["x"], r["y"] - bot["y"]))
                dist = math.hypot(nearest_red["x"] - bot["x"], nearest_red["y"] - bot["y"])
                if dist < 140:
                    ang = math.atan2(bot["y"] - nearest_red["y"], bot["x"] - nearest_red["x"])
                    bot["vx"], bot["vy"] = math.cos(ang) * speed, math.sin(ang) * speed
                    return

        ang = random.uniform(0, math.tau)
        bot["vx"], bot["vy"] = math.cos(ang) * (speed * 0.7), math.sin(ang) * (speed * 0.7)

    def _update_game(self, dt: float):
        if not self.match_running:
            return

        self.time_left = max(0.0, self.time_left - dt)
        p_speed, p_radius, p_power = self._player_stats()

        for ent in self.entities:
            if ent["hit_cooldown"] > 0.0:
                ent["hit_cooldown"] = max(0.0, ent["hit_cooldown"] - dt)

            if ent["eliminated"]:
                continue

            if ent["is_player"]:
                if ent["frozen"]:
                    ent["vx"], ent["vy"] = 0.0, 0.0
                else:
                    dx = dy = 0.0
                    if "w" in self.pressed_keys or "up" in self.pressed_keys:
                        dy -= 1.0
                    if "s" in self.pressed_keys or "down" in self.pressed_keys:
                        dy += 1.0
                    if "a" in self.pressed_keys or "left" in self.pressed_keys:
                        dx -= 1.0
                    if "d" in self.pressed_keys or "right" in self.pressed_keys:
                        dx += 1.0
                    length = math.hypot(dx, dy)
                    if length > 0:
                        ent["vx"] = (dx / length) * p_speed
                        ent["vy"] = (dy / length) * p_speed
                    else:
                        ent["vx"] = ent["vy"] = 0.0
            else:
                self._update_bot(ent)

            ent["x"] = max(24.0, min(WIDTH - 24.0, ent["x"] + ent["vx"]))
            ent["y"] = max(24.0, min(HEIGHT - 24.0, ent["y"] + ent["vy"]))

        active_reds = [e for e in self.entities if e["team"] == "red" and not e["eliminated"]]
        active_blues = [e for e in self.entities if e["team"] == "blue" and not e["eliminated"]]

        # Красные замораживают синих (3 касания = вылет синего)
        touched_blue_ids = set()
        for red in active_reds:
            reach = p_radius if red["is_player"] else 15.0
            power = p_power if red["is_player"] else 1.0
            for blue in active_blues:
                if blue["frozen"] or blue["hit_cooldown"] > 0.0:
                    continue
                if math.hypot(red["x"] - blue["x"], red["y"] - blue["y"]) <= reach + 13.0:
                    touched_blue_ids.add(id(blue))
                    blue["progress"] = min(1.0, blue["progress"] + dt * 2.6 * power)
                    if blue["progress"] >= 1.0:
                        blue["hits"] += 1
                        blue["progress"] = 0.0
                        blue["hit_cooldown"] = 0.6

                        ang = math.atan2(blue["y"] - red["y"], blue["x"] - red["x"])
                        blue["x"] = max(24.0, min(WIDTH - 24.0, blue["x"] + math.cos(ang) * 18.0))
                        blue["y"] = max(24.0, min(HEIGHT - 24.0, blue["y"] + math.sin(ang) * 18.0))

                        if blue["hits"] >= MAX_HITS_TO_ELIMINATE:
                            blue["eliminated"] = True
                            blue["frozen"] = False
                            self.game_banner_lbl.configure(text=f"🚪 {blue['name']} вылетел (3 касания)!")
                        else:
                            blue["frozen"] = True

        for blue in active_blues:
            if id(blue) not in touched_blue_ids and not blue["frozen"] and blue["progress"] > 0.0:
                blue["progress"] = max(0.0, blue["progress"] - dt * 1.5)

        # Синие могут выбить красных за 3 касания
        touched_red_ids = set()
        for blue in [b for b in active_blues if not b["frozen"]]:
            reach = p_radius if blue["is_player"] else 15.0
            power = p_power if blue["is_player"] else 1.0
            for red in active_reds:
                if red["eliminated"] or red["hit_cooldown"] > 0.0:
                    continue
                if math.hypot(blue["x"] - red["x"], blue["y"] - red["y"]) <= reach + 13.0:
                    touched_red_ids.add(id(red))
                    red["progress"] = min(1.0, red["progress"] + dt * 2.4 * power)
                    if red["progress"] >= 1.0:
                        red["hits"] += 1
                        red["progress"] = 0.0
                        red["hit_cooldown"] = 0.6

                        ang = math.atan2(red["y"] - blue["y"], red["x"] - blue["x"])
                        red["x"] = max(24.0, min(WIDTH - 24.0, red["x"] + math.cos(ang) * 18.0))
                        red["y"] = max(24.0, min(HEIGHT - 24.0, red["y"] + math.sin(ang) * 18.0))

                        if red["hits"] >= MAX_HITS_TO_ELIMINATE:
                            red["eliminated"] = True
                            self.game_banner_lbl.configure(text=f"🚪 Красный {red['name']} вылетел (3 касания)!")

        for red in active_reds:
            if id(red) not in touched_red_ids and red["progress"] > 0.0:
                red["progress"] = max(0.0, red["progress"] - dt * 1.5)

        # Синие размораживают замороженных союзников
        rescuing_blue_ids = set()
        for rescuer in [b for b in active_blues if not b["frozen"]]:
            reach = p_radius if rescuer["is_player"] else 15.0
            power = p_power if rescuer["is_player"] else 1.0
            for frozen_blue in [b for b in active_blues if b["frozen"]]:
                if math.hypot(rescuer["x"] - frozen_blue["x"], rescuer["y"] - frozen_blue["y"]) <= reach + 14.0:
                    rescuing_blue_ids.add(id(frozen_blue))
                    frozen_blue["unfreeze_prog"] = min(1.0, frozen_blue["unfreeze_prog"] + dt * 2.2 * power)
                    if frozen_blue["unfreeze_prog"] >= 1.0:
                        frozen_blue["frozen"] = False
                        frozen_blue["unfreeze_prog"] = 0.0

        for frozen_blue in [b for b in active_blues if b["frozen"]]:
            if id(frozen_blue) not in rescuing_blue_ids and frozen_blue["unfreeze_prog"] > 0.0:
                frozen_blue["unfreeze_prog"] = max(0.0, frozen_blue["unfreeze_prog"] - dt * 1.2)

        blues_now = [e for e in self.entities if e["team"] == "blue" and not e["eliminated"]]
        reds_now = [e for e in self.entities if e["team"] == "red" and not e["eliminated"]]
        frozen_cnt = sum(1 for b in blues_now if b["frozen"])
        elim_cnt = sum(1 for e in self.entities if e["eliminated"])
        self.game_frozen_lbl.configure(text=f"❄️ {frozen_cnt}/{len(blues_now)} | 🚪 {elim_cnt}")

        if not reds_now:
            self._finish_match("blue")
        elif not blues_now or frozen_cnt == len(blues_now):
            self._finish_match("red")
        elif self.time_left <= 0.0:
            self._finish_match("blue")

    def _finish_match(self, winner: str):
        self.match_running = False
        winner_ru = "КРАСНЫХ" if winner == "red" else "СИНИХ"
        if self.player_team == winner:
            self.trophies += 2
            self.last_result = f"Победа {winner_ru}! Ты получил +2 кубка!"
        else:
            self.last_result = f"Победа {winner_ru}. Награда: +0 кубков."
        self.game_banner_lbl.configure(text=f"{self.last_result} Нажми «Главный экран» или «Заново».")
        self.refresh_all_ui()

    def _draw_progress_bar(self, x: float, y: float, ratio: float, fill_color: str):
        if ratio <= 0.0:
            return
        bar_w = 28.0
        bar_h = 5.0
        x0 = x - bar_w / 2
        y0 = y - 34.0
        self.canvas.create_rectangle(x0, y0, x0 + bar_w, y0 + bar_h, fill="#1e293b", outline="#475569")
        self.canvas.create_rectangle(x0, y0, x0 + bar_w * ratio, y0 + bar_h, fill=fill_color, outline="")

    def _draw_game(self):
        self.canvas.delete("all")
        _, p_radius, _ = self._player_stats()

        for ent in self.entities:
            if ent["eliminated"]:
                continue

            r = 13.0
            color = "#7dd3fc" if ent["frozen"] else ("#ef4444" if ent["team"] == "red" else "#3b82f6")

            if ent["is_player"]:
                self.canvas.create_oval(
                    ent["x"] - p_radius,
                    ent["y"] - p_radius,
                    ent["x"] + p_radius,
                    ent["y"] + p_radius,
                    outline="#fde047",
                    dash=(3, 3),
                )

            self.canvas.create_oval(
                ent["x"] - r,
                ent["y"] - r,
                ent["x"] + r,
                ent["y"] + r,
                fill=color,
                outline="#fde047" if ent["is_player"] else "#ffffff",
                width=2.5 if ent["is_player"] else 1.2,
            )

            if ent["is_player"] and self.equipped_accessory:
                acc = next((a for a in ACCESSORIES if a["id"] == self.equipped_accessory), None)
                if acc:
                    self.canvas.create_text(ent["x"], ent["y"] - 21, text=acc["icon"], font=("Arial", 14))

            if ent["frozen"] and ent["unfreeze_prog"] > 0.0:
                self._draw_progress_bar(ent["x"], ent["y"], ent["unfreeze_prog"], "#4ade80")
            elif ent["progress"] > 0.0:
                bar_col = "#38bdf8" if ent["team"] == "blue" else "#f87171"
                self._draw_progress_bar(ent["x"], ent["y"], ent["progress"], bar_col)

            hits_txt = f" [{ent['hits']}/{MAX_HITS_TO_ELIMINATE}]" if ent["hits"] > 0 else ""
            label = f"❄️{hits_txt}" if ent["frozen"] else f"{ent['name']}{hits_txt}"
            self.canvas.create_text(ent["x"], ent["y"] + 23, text=label, fill="#e2e8f0", font=("Arial", 9, "bold"))

    def refresh_all_ui(self):
        self.home_trophies_lbl.configure(text=f"🏆 {self.trophies} кубков")
        self.game_trophies_lbl.configure(text=f"🏆 {self.trophies}")
        self.home_status_lbl.configure(text=self.last_result)

        for key, (lbl, btn, label_txt) in self.home_cheat_rows.items():
            lvl = self.cheats[key]
            cost = self._cheat_cost(lvl)
            lbl.configure(text=f"{label_txt}: ур. {lvl}")
            btn.configure(text=f"Улучшить ({cost})", state="normal" if self.trophies >= cost else "disabled")

        for item in ACCESSORIES:
            acc_id = item["id"]
            btn = self.home_acc_buttons[acc_id]
            if self.equipped_accessory == acc_id:
                btn.configure(text="Надето", bg="#16a34a", state="normal")
            elif acc_id in self.owned_accessories:
                btn.configure(text="Надеть", bg="#2563eb", state="normal")
            else:
                btn.configure(text="Купить", bg="#26324d", state="normal" if self.trophies >= item["cost"] else "disabled")

    def _tick(self):
        dt = 0.03
        if self.screen == "game":
            self._update_game(dt)
            self._draw_game()
            self.game_timer_lbl.configure(text=f"⏱ {self.time_left:.1f}с")
        self.root.after(30, self._tick)


if __name__ == "__main__":
    root = tk.Tk()
    app = FreezeTagApp(root)
    root.mainloop()
