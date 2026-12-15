<div dir="rtl">

# 🧩 طراحی الگوریتم: شبه‌کد و تقسیم الگوریتم به اجزا

### پروژه هوش مصنوعی: بازی دوز — گام پنجم، نقش طراحی

| | |
|---|---|
| **نام دانشجو** | ........... |
| **شماره دانشجویی** | ........... |

---

## 🎯 خلاصه

عامل ما در هر نوبت یک **وضعیت صفحه** می‌گیرد و **یک خانه** برمی‌گرداند. الگوریتم‌ها را به اجزای کوچک و قابل‌تست تقسیم کرده‌ام تا هر عضو گروه یک بخش را پیاده‌سازی کند و بخش «داده و ارزیابی» بتواند هر جزء را جداگانه آزمون کند.

```
 وضعیت صفحه ──► [۱ قوانین بازی] ──► حرکت‌های مجاز
                                         │
       ┌─────────────────────────────────┼───────────────────────────┐
       ▼                                 ▼                           ▼
 [۲ Minimax + آلفا-بتا]        [۳ قاعده برد/بلاک]           [۴ ترجیح وسط/گوشه]
  (حد بالا، بهینه)             (ویژگی جدید ۱)                (ویژگی جدید ۲)
       └─────────────────────────────────┼───────────────────────────┘
                                         ▼
                                 یک خانه (حرکت منتخب)
                                         │
                                         ▼
                        [۵ چارچوب ارزیابی: بازی‌ها، Score، نرخ حرکت بهینه]
```

---

## 1️⃣ تقسیم الگوریتم به اجزا

| # | جزء | ورودی | خروجی | فایل / تابع پروژه | تست مربوط |
|---|---|---|---|---|---|
| ۱ | **قوانین بازی** | صفحه، حرکت | صفحه جدید، برنده، مساوی، خطا برای حرکت نامعتبر | `Board.play / winner / is_draw / legal_moves` | `TestBoardRules` (۹ تست) |
| ۲ | **Minimax + آلفا-بتا** | صفحه | بهترین خانه | `MinimaxAgent.choose / _minimax` | `TestMinimaxOnAllStates` |
| ۳ | **قاعده برد/بلاک** | صفحه | خانه برنده یا بلاک، وگرنه تصادفی | `WinBlockAgent`, `completing_moves` | `TestRuleAgents` |
| ۴ | **ترجیح موقعیتی** | صفحه | مثل ۳ ولی وسط ← گوشه ← لبه | `WinBlockPositionalAgent` | `TestRuleAgents` |
| ۵ | **چارچوب ارزیابی** | عامل، حریف، تعداد بازی | برد/مساوی/باخت، Score، بازه اطمینان | `evaluate_matchup`, `optimal_move_rate` | گام ۴ (نوت‌بوک ارزیابی) |

---

## 2️⃣ شبه‌کد

### ۲.۱ قوانین بازی

```text
function LEGAL_MOVES(board):
    return [i for i in 0..8 if board[i] is EMPTY]

function WINNER(board):
    for each line (a, b, c) in the 8 win lines:        # 3 rows, 3 columns, 2 diagonals
        if board[a] != EMPTY and board[a] == board[b] == board[c]:
            return board[a]
    return NONE

function IS_OVER(board):
    return WINNER(board) != NONE or LEGAL_MOVES(board) is empty

function PLAY(board, move):                              # raises error if invalid
    require 0 <= move <= 8 and integer
    require board[move] is EMPTY
    require not IS_OVER(board)
    board[move] = board.turn
    board.turn  = other(board.turn)
```

### ۲.۲ Minimax با هرس آلفا-بتا

```text
function CHOOSE_MOVE_MINIMAX(board):
    me        = board.turn
    best_score = -2
    best_move  = NONE
    for each move in LEGAL_MOVES(board):                 # order 0..8
        child = COPY(board); PLAY(child, move)
        score = MINIMAX(child, me, alpha = -2, beta = +2)
        if score > best_score:                           # strict: first best move wins ties
            best_score = score
            best_move  = move
    return best_move

function MINIMAX(board, me, alpha, beta):
    w = WINNER(board)
    if w != NONE:                 return +1 if w == me else -1
    if board is full (draw):      return 0
    if board.turn == me:                                  # maximizing player
        best = -2
        for each move in LEGAL_MOVES(board):
            child = COPY(board); PLAY(child, move)
            best  = max(best, MINIMAX(child, me, alpha, beta))
            alpha = max(alpha, best)
            if alpha >= beta: break                       # beta cut-off
        return best
    else:                                                 # minimizing player (opponent)
        best = +2
        for each move in LEGAL_MOVES(board):
            child = COPY(board); PLAY(child, move)
            best  = min(best, MINIMAX(child, me, alpha, beta))
            beta  = min(beta, best)
            if alpha >= beta: break                       # alpha cut-off
        return best
```

### ۲.۳ قاعده برد/بلاک (ویژگی جدید ۱)

```text
function COMPLETING_MOVES(board, player):
    result = []
    for each line (a, b, c):
        cells = [board[a], board[b], board[c]]
        if count(cells, player) == 2 and count(cells, EMPTY) == 1:
            result.append(the empty cell of that line)
    return result

function CHOOSE_MOVE_WINBLOCK(board):
    me, opp = board.turn, other(board.turn)
    if COMPLETING_MOVES(board, me) not empty:  return its first element     # win now
    if COMPLETING_MOVES(board, opp) not empty: return its first element     # block
    return random choice from LEGAL_MOVES(board)
```

### ۲.۴ ترجیح موقعیتی (ویژگی جدید ۲)

```text
function CHOOSE_MOVE_POSITIONAL(board):
    (same win and block steps as above)
    for tier in [ {4}, {0,2,6,8}, {1,3,5,7} ]:           # center, corners, edges
        options = tier ∩ LEGAL_MOVES(board)
        if options not empty: return random choice from options
```

> دلیل طراحی: در EDA خانه وسط بیشترین ارتباط را با برد داشت (Cramér's V ≈ ۰٫۳۵) و بعد گوشه‌ها (≈ ۰٫۱۴) و لبه‌ها (≈ ۰٫۱۰).

### ۲.۵ چارچوب ارزیابی

```text
function EVALUATE_MATCHUP(agent, opponent, N):
    for i in 0..N-1:
        if i is even: agent plays X (first)  else: agent plays O (second)
        play the game; score_i = 1 (win) | 0.5 (draw) | 0 (loss)
    score = mean(score_i)
    ci95  = 1.96 * std(score_i) / sqrt(N)
    return win%, draw%, loss%, score, ci95

function OPTIMAL_MOVE_RATE(agent, test_states, samples):
    hits = total = 0
    for each non-terminal state s in test_states:
        for k in 1..samples:
            hits  += (agent.choose(s) in s.best_moves)
            total += 1
    return hits / total
```

---

## 3️⃣ قرارداد هر جزء (پیش‌شرط / پس‌شرط)

| جزء | پیش‌شرط | پس‌شرط |
|---|---|---|
| `choose(board)` برای همه عامل‌ها | بازی تمام نشده است | خانه برگشتی **خالی و مجاز** است؛ **صفحه ورودی تغییر نمی‌کند** |
| `MinimaxAgent.choose` | – | برای هر صفحه، حرکتی از مجموعه `best_moves` برمی‌گرداند؛ قطعی است (در تساوی، اولین حرکت) |
| `WinBlock*` | – | اگر برد فوری وجود دارد همان را می‌زند؛ وگرنه اگر حریف تهدید دارد آن را می‌بندد |
| `Board.play` | حرکت صحیح و خانه خالی | در غیر این صورت `ValueError` |
| `evaluate_matchup` | N زوج است | نیمی از بازی‌ها را عامل شروع می‌کند |

---

## 4️⃣ پیچیدگی

| الگوریتم | تعداد گره‌های جست‌وجو از صفحه خالی | توضیح |
|---|---|---|
| Minimax بدون هرس | **۵۴۹٬۹۴۶** | همه دنباله‌های ممکن بازی |
| Minimax با آلفا-بتا | **حدود ۳۰٬۷۰۰** | حدود **۵٫۶٪** گره‌های حالت بدون هرس |
| قاعده برد/بلاک | حداکثر ۸ خط × ۳ خانه | عملاً ثابت (O(1)) |

> اعداد بالا را با شمارش واقعی گره‌ها روی کد خودمان به‌دست آورده‌ام. آلفا-بتا نتیجه را تغییر نمی‌دهد، فقط سرعت را بالا می‌برد.

---

## 5️⃣ ریسک‌ها و نکات طراحی

1. **ضعف شناخته‌شده در قاعده‌محورها:** عامل `WinBlock+Positional` در برابر **فورک** (مثلاً دو گوشه مقابل با O وسط) گوشه می‌گیرد و می‌بازد. Minimax این وضعیت را درست حل می‌کند. این مورد در تست `fork_defence` ثبت شده است.
2. **قطعی بودن Minimax:** در تساوی همیشه اولین حرکت را می‌زند. حریف قطعی فقط مسیرهای محدودی از بازی را پیش می‌آورد، پس نتیجه بازی با او به‌تنهایی کیفیت تصمیم‌ها را نشان نمی‌دهد.
3. **تصادفی بودن عامل‌ها:** برای تکرارپذیری باید `random.Random(seed)` به هر عامل داده شود.
4. **تغییر ناخواسته صفحه:** عامل نباید صفحه ورودی را تغییر دهد؛ برای جست‌وجو از `copy()` استفاده می‌شود و تست جداگانه دارد.

---

## 6️⃣ تقسیم کار این گام

| نقش | کار | وضعیت |
|---|---|---|
| **طراحی** | شبه‌کد و تقسیم الگوریتم (همین سند) | ✅ |
| کدنویسی | پیاده‌سازی نهایی اجزا و ویژگی جدید گروه | نمونه اولیه آماده است (`win_block_agent.py`) |
| **داده و ارزیابی** | آماده‌سازی ورودی‌های تست و تست الگوریتم | ✅ ۲۷ تست موفق (`tests/`) |
| مستندات | ثبت در README | ⏳ |

</div>
