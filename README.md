# 🏛️ Triumvirate Strategy Skill 三賢人商業策略辯論

> **"The most effective decision prep happens before taking anyone's time — sharpening your own thinking first."**
>
> **「最有效率的決策準備，是在佔用任何人的時間之前，先把自己的思考打磨到位。」**

---

## What is this? / 這是什麼？

An [Agent Skill](https://agentskills.io/) that transforms Claude into a panel of three AI advisors who **debate each other** to stress-test your business strategy.

一個 Agent Skill，讓 Claude 變成三位 AI 顧問，透過**互相辯論**來壓力測試你的商業策略。

Unlike asking AI for a single opinion, this skill runs a structured 4-round debate where advisors actively challenge, refute, and revise each other's positions — producing insights that no single perspective could achieve alone.

不同於問 AI 要一個意見，這個 Skill 會執行結構化的四輪辯論，顧問之間會主動挑戰、反駁、修正彼此的立場——產出單一視角無法達到的洞察。

## The Three Advisors / 三位顧問

| Advisor | Role | Lens |
|---|---|---|
| 🧭 **Creative Strategist** 創意策略師 | Divergent thinking | Opportunities, differentiation, unconventional angles |
| 🔍 **Market Skeptic** 市場懷疑者 | Assumption killer | Evidence gaps, unvalidated hypotheses, market risks |
| 📊 **Financial Realist** 財務現實主義者 | Execution feasibility | Unit economics, cost structure, phased milestones |

## The 4-Round Debate / 四輪辯論

```
Round 1: Independent Positions    各自表態 — Each advisor states their analysis independently
     ↓
Round 2: Cross-Examination        互相反駁 — Each advisor challenges the other two
     ↓
Round 3: Revision & Concession    修正讓步 — Advisors revise positions after being challenged
     ↓
Round 4: Convergence Report       收斂共識 — Consensus, disputes, and recommended actions
```

**Round 3 is the key differentiator.** Most multi-perspective frameworks stop at "here are different opinions." This skill forces genuine intellectual revision — advisors must acknowledge valid criticisms and adjust their positions. This is where real insight emerges.

**第三輪是核心差異。** 多數多視角框架停在「這裡是不同意見」。這個 Skill 強制真正的智識修正——顧問必須承認有效的批評並調整立場。真正的洞察在這裡產生。

## Screenshots / 實際效果

### Round 1 — Independent Positions 各自表態

Each advisor states their position independently. Notice the stance badges (⚡ 力挺但要換玩法 / ⊘ 現在不行 / ⚠️ 條件式支持) that immediately signal each advisor's direction.

每位顧問獨立表態。注意立場標籤一眼就能看出每位顧問的方向。

![Round 1: Independent Positions](assets/round1-independent-positions.jpg)

### Round 2 — Cross-Examination 互相反駁

This is where the sparks fly. Each advisor directly attacks the other two's arguments with specific, concrete challenges — not polite disagreement.

火花在這裡產生。每位顧問直接用具體論據攻擊另外兩人的觀點——不是禮貌性的不同意。

![Round 2: Cross-Examination](assets/round2-cross-examination.jpg)

### Round 3 — Revision & Concession 修正與讓步

The most important round. Advisors acknowledge valid criticisms, revise their positions, and state what they still firmly stand by. This is what separates real debate from three separate opinions.

最關鍵的一輪。顧問承認有效的批評、修正立場、並說明仍然堅持什麼。這是真正的辯論與三個獨立意見的差別。

![Round 3: Revision & Concession](assets/round3-revision-concession.jpg)

### Round 4 — Convergence Report 收斂共識

The final decision brief: consensus points, remaining disputes, prioritized action items with timeline tags, and assumptions that must be validated before proceeding.

最終決策簡報：共識結論、仍有分歧、按優先順序排列的行動清單（附時間標籤）、以及進場前必須驗證的假設。

![Round 4: Convergence Report](assets/round4-convergence-report.jpg)

![Round 4: Final Verdict](assets/round4-final-verdict.jpg)

## Theoretical Foundation / 理論基礎

This framework is a practical distillation of established decision-making methodologies:

- **Edward de Bono's Six Thinking Hats (1985)** — Structured parallel thinking from multiple perspectives. Used by Siemens, IBM, and thousands of organizations worldwide.
- **Amazon's PR/FAQ + Bar Raiser** — Multi-perspective stress-testing where "devil's advocates" challenge assumptions before execution.
- **Academic research on strategic cognition** — Studies confirm that combining inside-out (creative) and outside-in (market validation) perspectives with financial feasibility analysis produces superior decision quality.

## Installation / 安裝

### Claude Code

```bash
# Clone to your skills directory
git clone https://github.com/LionHuang/triumvirate-strategy.git ~/.claude/skills/triumvirate-strategy
```

### Claude.ai

1. Download this repository as a ZIP
2. Go to **Settings → Features → Custom Skills**
3. Upload the ZIP file
4. The skill will activate automatically when you discuss business strategy

### Other Platforms (Cursor, Codex, etc.)

Copy the `SKILL.md` and `references/` folder to your platform's skill directory. The Agent Skills format is compatible with 20+ coding agents.

## Usage / 使用方式

Simply ask a business strategy question. The skill activates automatically.

**Examples:**

```
我在考慮跟一間花藝工作室聯名合作，對方在不同城市但有穩定會員。值得投入嗎？

Should we expand into the Japanese market next quarter? We have one potential distributor but no local team.

我們的 B2B SaaS 產品要不要開放免費版來搶市佔？

Is pivoting from a service model to a product model the right move for our 10-person agency?
```

## Origin Story / 起源

I'm a Planning Director leading strategy across multiple experiential and F&B brands. Business decisions are my daily work — evaluating partnerships, market entry, resource allocation. My team is talented and I have co-founders for deep discussion, but I've found the most effective decision prep happens before taking anyone's time: sharpening my own thinking first.

我是一間設計公司的企劃總監，同時帶領團隊管理數個體驗與餐飲品牌的策略方向。商業決策是我每天的工作——合作評估、市場進入、資源配置——團隊裡不缺人才，也有共同創辦人能深度討論，但我發現最有效率的決策準備，是在佔用任何人的時間之前，先把自己的思考打磨到位。

This skill was built for exactly that — a tool to systematically challenge my reasoning from three opposing perspectives before I bring ideas to my team or partners. It doesn't replace team discussion; it raises the starting point of every conversation. After months of use, I realized this framework could help anyone who needs to think through strategy with clarity and speed.

這個 Skill 就是為此而生：一個讓我在提案給團隊或合夥人之前，先用三個對立視角系統化挑戰自己的工具。它不是取代團隊討論，而是讓每一次討論的起點更高。使用幾個月後，我意識到這個框架可以幫助所有需要快速理清策略思路的人。

## Contributing / 貢獻

This skill is designed for business strategy, but the underlying framework (Diverge → Challenge → Revise → Converge) can be adapted to any domain. Contributions welcome:

- **Domain adaptations**: Policy analysis, product design, career decisions
- **Role refinements**: Better prompts for the three advisors
- **Language support**: Additional language versions
- **Case studies**: Real examples of the skill in action (anonymized)

## License

MIT

---

*Built with 🧠 by Q Design — where design thinking meets AI-augmented decision making.*

*由 Q Design 出品——設計思維與 AI 增強決策的交會點。*
