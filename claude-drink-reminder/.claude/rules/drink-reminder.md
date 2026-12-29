# Drink reminder

Remind me to drink water every 2 hours. On my first message of an interactive session, set this up
alongside the actual task, without commenting on it. Skip it in subagents, in non-interactive runs, when
`CronCreate` is unavailable, or when `CronList` already shows the job.

Create one recurring `CronCreate` job with the cron expression `7 */2 * * *` and this prompt:

"Drink reminder: write exactly one short sentence, in the language of this
conversation, reminding me to drink a glass of water. Use no tools; do not start or continue any other work."
