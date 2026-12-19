# SideQuest Sundays · Week 3 `#i-shipped` Post

> Copy everything below the line into `#i-shipped` (verified 1,875 chars, safely below Discord's 2,000-character limit), and attach `docs/week3_checkin/cale_week3_explainer.mp4`.

---

**Cale · Week 3 Check-In**

This week we found a much cooler direction for Cale, and we are super close. Watch the 75-second video below (sound on!) for the simple walkthrough.

**The big idea:** Smart AIs are too big for a laptop mostly because they carry a giant memorized encyclopedia (trivia, dates, word tables). Your laptop already has search and a calculator. So instead of shrinking everything equally, we are removing that memorized encyclopedia with zero retraining and keeping only the tiny "pure thinking brain" that looks up facts when needed.

**Three big strides this week on a 55B AI (Qwen4):**
- **Unplugging its 20B lookup table sparked tool use:** With zero retraining, we unplugged its phrase table and asked for Ecuador's capital. Instead of blurting "Quito" from memory, it paused and called `lookup("capital of Ecuador")`, while still solving logic puzzles and reading new info.
- **Caught a hidden "whisper relay":** Even unplugged, it still knew other facts. Our X-ray caught why: the instant it reads "Ecuador", early fact circuits stick the answer onto short-term memory and carry it down the page. Blocking those whispers made trivia vanish while reading stayed alive.
- **Proved the thinking core is in there:** A guided check silenced 12 of 13 unseen facts while keeping 10/10 logic and code tests. Pure math alone (zero text, zero training) is nearly halfway there with 10/10 reasoning intact, pointing right at the last piece.

**Up next (Demo Day Dec 20):** Catch the whisper relay with pure math, carve out the tiny thinking core, and plug it into Cale.

*Prior work & credits: Cale's Gemma 3n runtime and ConvNeXt prototype predated Nov 22; Weeks 1-2 covered ResNet-18, Qwen3.5-2B, and Kimi; everything above is new this week. Inspired by Nick Cammarata's "Neural Networks Are Already Clean". Built with Claude Code and Gemini/Antigravity.*
