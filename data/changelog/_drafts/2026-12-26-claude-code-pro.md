# Draft: possible change on `claude-code-pro`
- Tool: `claude-code`
- Source: https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-or-max-plan
- Detected: 2026-12-26
- Status: **needs human verification**

## AI draft summary (verify before using)
_No AI summary (no API key configured)._

## New text on the page
```text
Pro, Max, and Ultra plans
All Collections Claude Code Use Claude Code with your Pro, Max, or Ultra plan
Use Claude Code with your Pro, Max, or Ultra plan
This article applies to individual consumers using Pro, Max, or Ultra plan subscriptions to access Claude Code. If you’re a member of a Team or Enterprise plan organization, see Use Claude Code with your Team or Enterprise plan .
Claude Code is a coding tool that gives you access to Claude models directly in your terminal or supported IDE, allowing you to delegate complex coding tasks while maintaining transparency and control. With Pro, Max, and Ultra plans, you now have access to both Claude on the web, desktop, and mobile apps and Claude Code in your terminal with one unified subscription.
How to connect Claude Code to your Pro, Max, or Ultra plan
Ensure you have an active Pro, Max, or Ultra plan subscription
This will connect your Pro, Max, or Ultra plan subscription to Claude Code.
Having trouble using your Pro, Max, or Ultra plan to access Claude Code?
Important: If you have an ANTHROPIC_API_KEY environment variable set on your system, Claude Code will use this API key for authentication instead of your Claude subscription (Pro, Max, Ultra, Team, or Enterprise plans), resulting in API usage charges rather than using your subscription's included usage. See this article for more information: Managing API key environment variables in Claude Code .
Your Pro, Max, or Ultra plan also covers Claude Code in supported IDEs, including VS Code, Cursor and other VS Code forks, and JetBrains IDEs like IntelliJ and PyCharm. Log in with the same Claude credentials you use in the terminal. IDE usage counts toward the same usage limits shared across Claude and Claude Code.
Pro and Max plans have a five-hour session limit and a weekly limit. Ultra plans have a weekly limit, and verified Ultra accounts don't have a five-hour session limit. Learn more.
Max and Ultra plans also have a separate weekly limit for Fable. These limits are shared across Claude and Claude Code, meaning all activity in both tools counts against the same limits. To help you monitor your usage, you’ll see warning messages as you approach any limit.
If you reach your five-hour session limit while Claude Code is partway through a response, it may keep working briefly so it can finish the step in progress instead of stopping mid-step. While this happens, you’ll see “Usage limit reached · wrapping up” in Claude Code. This wrap-up allowance is small and capped, and the usage counts toward your weekly limit. It applies only to a response that’s already in progress, not to a new message you send after reaching your limit.
On the Pro plan, it applies up to once per weekly usage period. On the Max plan, it can apply each time you reach a five-hour session limit, within your weekly limit. Verified Ultra accounts don't have a five-hour limit, so the wrap-up allowance doesn't apply. If your Ultra account has a temporary limit, the wrap-up allowance works the same way as on the Max plan until the limit is removed.
It’s rolling out gradually, so it may not be available on your account yet. Learn more about the Claude Code wrap-up allowance .
Consider upgrading to the Max plan if you consistently hit limits and need more capacity for larger repositories.
Enable usage credits to keep using Claude with your Pro plan after you reach your five-hour session limit or your weekly limit.
Consider upgrading to the Ultra plan if you consistently hit limits.
Enable usage credits to keep using Claude with your Max plan after you reach your five-hour session limit, your general weekly limit, or your separate weekly limit for Fable.
Monthly API credits included with the Max plan can’t be used in Claude Code or the Claude apps, including for usage credits. Learn more about monthly API credits for Max, Ultra, and Team plans .
Wait until your usage limits reset.
Enable usage credits to keep using Claude with your Ultra plan after you reach your general weekly limit, or your separate weekly limit for Fable.
Switch to a Claude Console account and purchase API usage credits for intensive coding sprints.
Monthly API credits included with the Ultra plan can’t be used in Claude Code or the Claude apps, including for usage credits. Learn more about monthly API credits for Max, Ultra, and Team plans .
Usage will be billed at standard API rates (distinct from Pro/Max/Ultra plan pricing).
To maintain usage strictly within your Pro, Max, or Ultra plan allocation:
Run claude auth logout in your terminal.
Run claude auth login and authenticate using only your Pro, Max, or Ultra plan credentials.
After this, Claude Code uses your plan instead of API credits, and you won't be prompted to use API credits when you reach your limits. If you have usage credits turned on, Claude Code can still use them. To use only your plan allocation, turn off usage credits in Settings > Usage .
To maintain your Pro, Max, or Ultra plan budget, simply decline API credit options when offered.
Understanding your Pro, Max, or Ultra plan invoices
Monthly API credits for Max, Ultra, and Team plans
How to connect Claude Code to your Pro, Max, or Ultra plan
```
