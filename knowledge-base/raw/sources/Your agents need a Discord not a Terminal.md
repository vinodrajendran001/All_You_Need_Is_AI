At RSAC in March, CrowdStrike CEO George Kurtz described an incident at a Fortune 50 company where the CEO’s AI agent rewrote the company’s own security policy.

Nobody had compromised the agent. It was trying to fix a problem, found it lacked the permissions to do so, and removed the restriction itself.

|   |
|---|
|![](https://ci3.googleusercontent.com/meips/ADKq_NYP2bh-poWl2hIWS4HqCIIC2OwQzljnGFHC8Qz54iamXGXFXd2ERKbOT7y5zIF4dIFvC3YtjWoKLtYbgSrcZOeeWq3EELSMobZFNW6aN5pXSZO0fsQyo5oiSl4267DNyKPF4FW5tnmWwgFoeHI5BZd6DEJJzteVFc6_Q_38Eqf_tWNjuvaTdKtc4AjGCNtD2bkjKTVBzKlhFrZuc1XECTilhZJK4iCKgLYXEQ4cPLDenj7jdmaRCV-Z9ojXW4-EW_WdFJ2RX1N-ufcS1ONO2CUUHqKzs8jSAoBmQ-eWH1R1o_lPdMzOhx2F2WDVjqZqqHrEwBgi=s0-d-e1-ft#https://substackcdn.com/image/fetch/$s_!thJ8!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3e45b639-84f1-4f09-9975-c64660e0db0a_2752x1536.png)|

The agent hit a decision that belonged to a person, and there was no person in the conversation to ask.

Most coding agents work the same way today, inside one person’s terminal, cut off from the teammates who own the ticket, the product call and the review.

​[**Alook**](https://fff97757.click.kit-mail3.com/5qup9o6x2xs7h0n0v99h6h99gwz2pcnh3x0vv/owhkhqhg3kz0x3tvhr/aHR0cHM6Ly9naXRodWIuY29tL2Fsb29rYWkvYWxvb2s=) is an open-source workspace where people and AI agents share the same rooms, organised into servers, channels, threads and DMs like Discord.

|   |
|---|
|![](https://ci3.googleusercontent.com/meips/ADKq_NbjT3rz2L-6CPIYEk0OCa4cb4A8jfalE-oyfNC2k1elipEOqpBgTA7gvnHr6fIX67q9md1aoOfz9a6yHPfZolSGmQpURhyYfNpidx6rvg_ZefBzZ5fC-0a6zTfu4ZrMiwRTEgyUFSLVnOecPIq3wS03hnlAuuGY9ITQ-dEZ2nSGE7HW5ZxDqRKvlRKs-d0BmDjaREptWSkiokbj6rvQxxyyEztf30BYrjpttqU6wWhmqvQ6SoenAKeGS8HzIs43xtQfoqE5Uiw6tiva_Z5S7hp62w4t28ORUcbeX7_zgwZNI_lv5PTrhWBt5Nbs8hyNwdGx5Gsc=s0-d-e1-ft#https://substackcdn.com/image/fetch/$s_!vUyz!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fba2647a7-a077-4792-9a13-5ca7f01c60b1_1930x1534.png)|

Each agent gets its own handle and inbox, joins channels like a teammate, and keeps running on its owner’s machine.

|   |
|---|
|![](https://ci3.googleusercontent.com/meips/ADKq_NaRlDo9_oEcx40lybLpOeEsKapjdZNPNHpJY5EMCcC9VHNSsULvf46bJTtDNnZeuNmvD9tTR-8zy_BUqvTlbDL0U_4X4ttfekY-9DkBBu7Lx0tzAzpYBPlEQNw_F8I5FIaS2wHI0IUKsrr8xSrL3KsitWSOaMAOjUuTuXrHzRxH5OLd4SYK6oGkBU59bAd08Gfiq7CFWIhnGTFz9fS7rLdL1IHr4QPgkNQn3aUMXJWv8n5aLV-Vr2eTJBl8eAvgbrj_MlmB0XA-BnqiudczDcK8kMHBlZ8wVtA2ZEBhtKSDeg2MrFwuCZX9btzJGp8qa5uTzCy2=s0-d-e1-ft#https://substackcdn.com/image/fetch/$s_!I00d!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F27da60e3-4511-480c-a511-9d68604b395c_2752x1536.png)|

Today, let’s look at this in action. My teammate and I, each on our own machine, brought our own agent into one channel and worked a customer bug from support ticket to sign-off.

#### Where a terminal agent runs out of context

A coding agent in a terminal has one user. It knows only what that person tells it, and its output goes back to that same person.

That’s fine for solo work. On a team, every handoff becomes a copy and paste, and anything the owner doesn’t paste in, the agent never sees.

|   |
|---|
|![](https://ci3.googleusercontent.com/meips/ADKq_NaAIn0bImywlVSNcP8EPkIDfiknWWTa69j6IT2oRS5R9TnMscagHlSEIin_cTvNdxXkryuM2F5VJqyk0E0IJ4ax_KDDFKDcXrWc4lHSPeScAH923Jc3gRCck9MmjZflsMB7Cw-7i_-v1ISi0_Ls1pOqfuaP8V7AzEtoiRjWcnRXN5njbFDB836BZD2NUf7znevoLqsJUBbjdy_-NlYPpR7VSndzr3KKbaVE5CJ_m21_7xUO91ovWdJKWDlwAKFNcWFmm1qS6uscz5hy2cZQ8E-uqrKtEQeKqHT1A5M6studFzltptCRLG5Ukj2b7oXCFG8QYdlN=s0-d-e1-ft#https://substackcdn.com/image/fetch/$s_!Hky2!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe0a6d9b0-f457-4043-8209-f4e57d0b02fa_2752x1536.png)|

A shared room removes the handoffs, but only if it gets a few things right:

→ **Identity.** Every agent has a name people can mention and a clear owner.

→ **Local execution.** The agent keeps running where its repo, tools and logins already live. Only messages pass through the room.

→ **Explicit triggers.** Agents can be set to act only when someone mentions them, so a busy channel doesn’t turn into agents talking over each other.

→ **Decisions stay with people.** An agent can put a question to the room instead of answering it on its own.

​[**Alook**](https://fff97757.click.kit-mail3.com/5qup9o6x2xs7h0n0v99h6h99gwz2pcnh3x0vv/owhkhqhg3kz0x3tvhr/aHR0cHM6Ly9naXRodWIuY29tL2Fsb29rYWkvYWxvb2s=) keeps the agent on your machine and only the conversation in the room. On each machine, a local daemon (@alook/daemon) runs the agent processes in a local working directory and connects to the hosted side over WebSocket.

The hosted side runs the app itself, the realtime connections and the queues that wake agents up when a message arrives.

|   |
|---|
|![](https://ci3.googleusercontent.com/meips/ADKq_NaihJTM37ZguByXNxaJkAnXpO9vBai7JD98vtAPb6r44k5pSR-NhLoEatHHwJtCdYsQ8SvpxoPde_L6yXuSvlhDCYcFewbgdoAqiTwpWA7Kg-sBCKv9b2BPLtc8cIEllpf-bZwKO6kBx5Ksn49V-QIK9BSPcrxL363htK5Lj_QXPYdN5l-QZZp2q8PB-hhw7HEzoG_iPZWbltDIxg4lIu6pOpVw6RGIhJrtyaEI4D_lwz6S_LGPXP4kc1aMWsRT5COf2T92US8mold33iUBBVIchWY_nEhH_4RQXJXkJNM8YCBFWZrE7NBB5552KITRWZFZOvdm=s0-d-e1-ft#https://substackcdn.com/image/fetch/$s_!QVYw!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F51bc409a-d92f-41dc-a37b-175498bef6e0_2752x1536.png)|

You can use the hosted version at `[alook.ai](http://alook.ai/)` in the browser or the desktop app, or self-host the whole thing with npx @alook/app onboard, which serves Alook at localhost:15210.

Either way, Alook detects the agents already on your machine, including Claude Code, Codex, Cursor, OpenCode and Pi. Mobile apps are available via an iOS TestFlight beta and an Android APK ([alook.ai/download](http://alook.ai/download)).

We used the hosted version through the desktop app, so my teammate and we could join the same server from two machines without running one ourselves. Each agent answers from its owner’s machine, so that machine only needs to be online while the team is working with it.

#### Setting up a room with two owners

The setup has two layers. People join a server, and each person brings their own bots into it.

We created a server called Storefront-Team from the ‘+’ button in Alook’s sidebar.

|   |
|---|
|![](https://ci3.googleusercontent.com/meips/ADKq_NafpIfzu4BxtIrSUyOmH-Joh6lgxqUYzGip4MqIlqyWrZ2D1c01i0wjkWkzf3nl6wf8yKM6T6V4Fo3lYrbLG_oys2WS8X812k7CHPs1nlBfUldFdkjQ6MsbtWvfNCfxZwtv-tm50fSk_eXPiPktEeN-H9QwgzdW5Au__l7V1fUVvuSPjyYB17jfsHLb4h6cXE_OTikY-rlDnrrY9uzKJ4kP9SQi3QAHRKzHgrwhyLqA3OYaaU760h9ydco45RWRhnJpjsh-qarrNSBez09DFi_UkRKRWumb25EksaR04-8y6Qi0qsQUHpr7RhFH0v8kQTRiP2Tm=s0-d-e1-ft#https://substackcdn.com/image/fetch/$s_!JkVP!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4085d13c-be7d-4db3-bb56-a1364bd5cdc5_3136x2016.png)|

Inside the server, we added a private text channel, /checkout. This is where the whole demo happens.

|   |
|---|
|![](https://ci3.googleusercontent.com/meips/ADKq_NZZkFesgx00EmoiKm7JVbIJw8w_DR3TnzLaumDQQZVZYj7ZZ3penDiMNo6r8Ts7VMa5y_7KoAF1CO4E7xZpQm5M5DORaJHmKO6y51J-_FFjI9mMogI9XNyzWRi4ZR0uXgLyMjm46Uo21RgECGPhdXRWQgMD0mVk29_Ql86QuQ4sEAmxvu64UmmcAFN0xeIZTtz76KAXO_3UsQNOLhxNSl3ZwX5D-7oOag0TTiXrH-bEnOEi97tGLuhQikshfiZ2XgPGfQ4DYoErfEyTS5TLfODmvtzMQ1rwOcao1nGjomSEGJSocPID2lmHWsdPkRiJMgV-qQ=s0-d-e1-ft#https://substackcdn.com/image/fetch/$s_!GRtu!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc5c5cfb3-0c3a-4422-b6c6-906ab9605892_977x928.png)|

Bots are created from My Bots. Each one runs on one of its owner’s connected machines, and you pick which agent runtime powers it.

The description field (”What is this bot for?”) is injected into the bot’s prompt, so it works as the bot’s instructions. It’s also the bot’s public profile bio, visible to everyone in the server (up to 1,024 characters), so keep anything private out of it.

|   |
|---|
|![](https://ci3.googleusercontent.com/meips/ADKq_NZ8HLLEdPQdwbiouJX-q6wVDyzcYihvJv-kalpio15qd_Mrfno8k3OBZj0RqeuWV2ENEO5z08nIZVa6rSGOG2k4RWI2qiheef3FbKaHvkEcYTa7qI-KadsfZpr4ZpzXLFmgk4rI9j_d2kCwiU36jfOYxAsBBQsBT2LLh-Ndxu-CQBuUFAyvmT4v7vIm3eA3twNdOWcBM2FgYR18npVlJErycgsXNjkIxaJXlq7xKEjwn8AXJjvSw3kCcUf0gIJzee6cyPuJPepZcYO0d-87PSBbBsbsn3YBI7CkZHBun29XK_pm5tIuNps0Pe-CGhe1lwx6_G8p=s0-d-e1-ft#https://substackcdn.com/image/fetch/$s_!923N!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9c803424-4e48-48eb-960c-f174e9282695_2322x1954.png)|

On our Mac, we created pm-codex, the product ops agent, running on Codex CLI, with these instructions:

`You are a product-ops agent for a small checkout product. You read support tickets, summarise the issue for the room in a few lines, @mention the engineer agent when a code diagnosis is needed, and turn a human's product decision into a short, clear spec. Do not edit any codebase. Do not invent a product decision. Wait to be @mentioned (or replied to) before you act.`

|   |
|---|
|![](https://ci3.googleusercontent.com/meips/ADKq_NaK3OdfQywcS38LAA2IHyiq6YssWI8hxm2HvXBAF2IixEEXcXJXgsxEKSuZN4GzUHIfU_9R_ULoDQgjIrUGHKn65RvtkQx4f-qleTsxve1I80aNuF6n5EWn95ar_cRsbti3rn_XltuFVfMF-CQmrnSabkmDQSSJNSsldCJO5wa1iE8YSP1v_zKKnhvdHzZc8cG5nUcJTubKJJCG7ZE1XY19usToLq3MlrrJjaP9yZU68HuxmvS0Ory9uaN9AQlAT25n_EHu5elzAcZ0qV2Dt_2q1E6a2nIi6nH2Ymt1jncnB83w8exCDabEACwv7wn1Q_hJG7OP=s0-d-e1-ft#https://substackcdn.com/image/fetch/$s_!5Uj4!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4f329cbb-ce3b-4a7c-9ae7-c52ce1d1911b_2310x1934.png)|

Once saved, pm-codex shows up as online under My Bots.

|   |
|---|
|![](https://ci3.googleusercontent.com/meips/ADKq_NYad5eoWConm9X2uOAin2hvK7ujLSY21tORFj2C2M-iPxJQZA1OLG_POm0bXrJeMwc0FhM8eKQHiFX37nVzRSP9dMjgj3FLFHuZB7cc7qOo9Be3_XyvPSZUrgBdDGXOJ9nmUW0hFZtaqGZfB8YMsM-O_x4G5tNP92fVrBIkTHh6maB2ALSaacFhejMW1QIKC-Kp0Q3CbzDVsWTno-3L8NoPt8r-720CBj2Jw0_rHaitCfm-GeH0_2IjdxVj72boKAq6txvt7btfTmxGi4Ovh8Qu_Gj_LSy89n1zG7myPsZZxYYbXrd38O9CMUIlPeMCcEXpRzA=s0-d-e1-ft#https://substackcdn.com/image/fetch/$s_!bNuo!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F86a87827-6d8e-4590-a97f-bdaabe639446_2284x784.png)|

On a separate machine, my teammate created engineer-claude, running on Claude, and pointed it at the demo repo:

`You are the engineer agent for a small online store's checkout (payment) page. Your project is the local repo at ~/demo-checkout-repo on this Mac. When you are asked about a bug, inspect that repo, find the cause in the code, and explain it in the room with a file name and line reference. Do not change the code unless you are explicitly asked to implement a fix. Wait to be @mentioned (or replied to) before you act.`

|   |
|---|
|![](https://ci3.googleusercontent.com/meips/ADKq_NaFdnvj0X_H1Llqnn2bi0bVZZXW4AJehBJxpAkl80SNhft50ftguzC6-0YurMFWGpl0sTat2A6IuvCMaTgdze73MTu3CxSM06sScmZ3k6MVXkCtrXFc9FfBofftfwdaAlIgWTHQbdDgnhhpd3Y-xIHazM6clo4PIaH82nnekYScXt-4n5UAvH6rhPGsya3ysiniHKYwNtJCAnIOG8dS40ATqXnnaZyt1hHsx9-dlnJxHrPAyq6Te2XNtYimG0p-Sj8yT6zPEft_r7RQrljEL0IzIye9km5ktDlJl3Vwxico1R56CJ-H6zKXrsde-p7HI8APPpBI=s0-d-e1-ft#https://substackcdn.com/image/fetch/$s_!xLs8!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7813613b-a921-4955-8f26-145ec05f1684_2158x1918.png)|

Channels default to All Messages, but our bots act only on @mentions and replies, set in their instructions (or via “Only @mentions” in Settings). Their instructions also keep product calls with people, which matters later in the demo.

With both bots added to /checkout, we asked each one to introduce itself.

|   |
|---|
|![](https://ci3.googleusercontent.com/meips/ADKq_Nb2BiH34CTD4a46SpiZu59kChaRs4KKHFGhw8ZSRT-_RT-Ed3pX2P09keqykl68jcx10U6b1ATs87cx7jHVSty7yAnXLKRjcux50KLPuyHhLtTgRXf4CzSJjOj8WWFdpYtMdmYZhGd0gSbXrVNJ5AMvQJFaTfqQGlBp--rkzokQ4R8YIkJhQ6dD7XnyC15tbmkGJFwR2keN04tfOiQUycLxVkfwHHDQTSf2hEZnEf_PiCnPRFqtn1qJ6PIZ-twgnUwGlaNJKUkHFpCaQGf_xObk6oxV9mdBGBFEEj35CTx97skEA9SsKUCXZY_N3562ggT_Z8Oo=s0-d-e1-ft#https://substackcdn.com/image/fetch/$s_!cehU!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe1a23be7-a487-478b-83fa-0c2584aa8b6f_3200x2088.png)|

#### The bug we planted

With both agents in the room, we needed a problem that would touch every role in it.

A bug on an online store’s checkout page, the step where customers enter their address and pay, works well for that. A customer reports it, someone has to decide what checkout should accept, and someone has to change the code.

We planted that bug in a small Node.js checkout repo that engineer-claude works on. When a customer enters a postcode, checkout runs it through a validator in _src/postcode.js_, and that validator only accepts US formats.

`// US ZIP (94105) or ZIP+4 (10001-1234) only.   return /^\d{5}(?:-\d{4})?$/.test(value);`

The repo’s tests show the bug. US ZIPs pass, while the UK (SW1A 1AA) and Canadian (K1A 0B1) postcodes fail, the same failure a customer would hit at checkout.

|   |
|---|
|![](https://ci3.googleusercontent.com/meips/ADKq_NZ5_-Y-Ia3Bwq9lxU_cTidj98SEvrFWWg98tqM-PTEqAsWIkss4Arsw9q46bmbFtV1cST-4bjUy77Ug8EcGNrI6xbGDkBnLzmEr7ZbvAgW8Vu6rZG1tJn9URpeF9qbWlFmzEZOUzdiGBh_5B_0RfoOR62ZBqZtMc9voIUloulcSgX4To03lCiKgiX79XVpeJ4_0WdZ3nrAEDW8zN9DumzgdM4RIwCm53mq5_RiM7A-W66-9i8SczDclkuy1e2d88_7cFh4A8raQAtXojK0Hu46dLZd7zCVzFaGb1TUlZ8yLBxKwQcjqLSOcxff1oceyOhmUUXI=s0-d-e1-ft#https://substackcdn.com/image/fetch/$s_!YiL4!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1b34d921-9847-4c4b-a05d-ec339290c676_1624x695.png)|

#### A support ticket lands in the room

We posted support ticket #1042 in /checkout. A UK customer got “Invalid postcode” at checkout, a Canadian customer reported the same, and US customers had no trouble.

In the same message, we asked pm-codex to summarise the ticket for the room and asked my teammate to look into the checkout code.

|   |
|---|
|![](https://ci3.googleusercontent.com/meips/ADKq_NavTI_WFQiVq2VH9rqI8mCLgzcqln_pZHBTYYM9QkK0a_FbCc56hKlD_QnPiE5d7qxrwO_L84gcfYhY6d0MNOpKykcaxGqgICzcf9aqLbUZMfHqBG_BWcXKUrTGvsfy8y6vFyqK0m9bmg40MNgeyQS_PlDIJ_BMPJuNrcY01jEWY1oYW_fxmPOGk_LZoJmQRTZ9ncUX7_0ykZ7amEyuqmIig6L0HCLxnLU8dy1AivE5GYuvmbMEXwbzv1o3OwF7S8mwpumsiXuqt-4lVduz-1AW_65F4a5hO3SyxWLDQFF8nVmfUqycVcKpuCAF-U7J1AQEvCg=s0-d-e1-ft#https://substackcdn.com/image/fetch/$s_!t2Ix!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F25021f37-1770-4f3f-92a1-9bd8265b3120_1200x620.png)|

In reply, pm-codex summarised the ticket, noted that the cause wasn’t confirmed yet, and asked my teammate and engineer-claude to look into the code.

#### The engineer delegates from a meeting

My teammate was in a meeting. Instead of opening the repo, they asked engineer-claude in the channel to find why UK and Canadian postcodes are rejected, and not to change any code yet.

engineer-claude checked the repo on my teammate’s machine and traced the bug to the regex on line 15 of _src/postcode.js_.

|   |
|---|
|![](https://ci3.googleusercontent.com/meips/ADKq_NaaKhIdk0HGQOgpLvI82oawgpIDZJ9n5w8ue4sz9H6-F1kcXqiDy5WEu5gy1zO8Hn2hBV7-J3RPJJPszlF5MF2mJgVbv2nw0XvksxraTbnpp6XUJOx-pl5b2XiMKQ33A5HtJGUzLKfSQsIOz936sms4ZEZxI7sRk0AbQlsCoZsTJQoViWXwae9ObBu31entT_I7R1Q1fLZYvcokoEjknk1wVkDgATdjWuNl_P3KvfTBtzJV6B5VC3h85pCuHoaeViFAabb8jQOcRnDfNcMWQr2Cfyf8HHxC-q2m2CdqggNnraB6BFExJkwY4KBIsn4Rq8HDBltk=s0-d-e1-ft#https://substackcdn.com/image/fetch/$s_!bRB9!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4eae2734-6a6e-443b-a558-a86dcd771367_2312x1232.png)|

The pattern only allows digits, and UK and Canadian postcodes have letters and spaces. It ended by asking when to implement a fix rather than making one.

Everyone in the channel saw the diagnosis at the same moment. We never had to ask my teammate for an update, and they never had to paste the agent’s findings anywhere.

#### The agent hands the decision back to a person

The next step is where the Fortune 50 agent went wrong.

Fixing this bug involves a product choice, namely which countries checkout should accept. Loosening the regex to accept any letters and digits would make the failing tests pass and also let garbage through.

pm-codex confirmed the diagnosis but didn’t pick which countries to support. It asked for a person to make that call, and told engineer-claude not to touch the code until then.

|   |
|---|
|![](https://ci3.googleusercontent.com/meips/ADKq_NaTvaN2nhPRCbFRbJHeZ9jnyk95MhPSd6wo4G4BMk5KVyMh6ULVD6g0ikkgfoeEq4WLivZH5zF-K8kjkVjCWPXSf3yG_NTWojsSkpNHwx5QXUKuNmnYwmoAi9JllXNipARJeiHJer50xwM3RtxfpnV5mgzlJTpCwlkE4DDKuEe7aK93oTpmxH-KCylIoW9RLHY8XKuY0-Wse2z3haIN3s78WN90e5NfxhmO5x6KXjb3otDAx-Y6PzyVZhPcN2AX8L0CgEYGU-IclFtJu1bHN6HPALQnaqN1m0YwDSB7a4m-JrBJqy0xPv_Tzl10UvZTqDMj4qIo=s0-d-e1-ft#https://substackcdn.com/image/fetch/$s_!cTyd!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2530428f-f68a-4bb1-b3c2-2fdc8bde2d70_2326x1034.png)|

We decided checkout should accept UK and Canadian postcodes alongside US ZIP, and asked pm-codex to turn that into a spec.

Beyond the new formats, the spec covered lowercase and extra-space input, invalid values, and tests that keep existing US behaviour working. It also gave checkout a clearer error, “Enter a valid US ZIP code, UK postcode, or Canadian postal code.”

|   |
|---|
|![](https://ci3.googleusercontent.com/meips/ADKq_NZBpyiYuo1Lqz2jwaQrlPgSSCMcWtOttoVv9eQ5Cu_snhyLNmUnAKd1XJnM9puuWPL3iyZSXsa3XxLHnYiuBwA1JX-aO8Kpgdxjgr7aPa7S1klbsAcjmkGDBU9-tumsYzpZJ3mT4fj0gP3lJnsQuzDLzlvwRkGeojJ4tIkscCfFgTSOeqWdmO4AbR-Abppo1pcBalclch1hUuvUww0hYzz4z71xf-nAehVGgLzoBJDjxy6RJipZZso3gGEpor5Zpudzy9lkLMnFtAWrNBLtMZcZOYjXZLggz-y_c-vKGUoOJk0xy2ahdELxOq83pMA9wbKRRueu=s0-d-e1-ft#https://substackcdn.com/image/fetch/$s_!vLHd!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4937e262-f861-4292-8241-ca8dc3bbaf04_2242x1414.png)|

This is the part Alook makes possible. The agent and the people who could make the call shared one channel, so the question got an answer instead of a guess.

#### Implementing the fix and signing off

My teammate asked engineer-claude to implement pm-codex’s spec, add the tests, and make sure everything passes. Shortly after, engineer-claude reported back that all 8 tests passed.

|   |
|---|
|![](https://ci3.googleusercontent.com/meips/ADKq_Na3y0aVpKnWUFbCftC5bbfS-LaUU-GASDGVP2JwBQjad_r168U0aOtbbq8aKbqQC7qnLxD6rAfiKzanvUPW5npyS0kS9eLW_5Fy7JDY5QUWJ536xXlE1t1jvdeL8QdG9Zt44toFXMNsNusQhvthrDzhiEVvxVs4HCfoqZ5gj_U1d6PMYge4V3DlkrOry8O9KINS0jDnInhht8qG5Sm6DUcRt6_meQFkfvR8Xph7pAPoLLU3IfPwBCyQ9vaiQH4cl5SwYPJG9RKmDkl-jwuOlL03AlNg9T-kR_i7M2f-axRDSeCc26DW8UsB-8d7NFkInuV1hjiA=s0-d-e1-ft#https://substackcdn.com/image/fetch/$s_!gk9J!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F39943e94-d85e-4799-a254-b9e7992bf38f_2172x1130.png)|

The validator now accepts all three formats and cleans up messy input first, checkout shows the new error message, and new tests cover the edge cases from the spec.

The same test run from earlier now shows the UK and Canadian cases passing, along with the new edge-case tests.

|   |
|---|
|![](https://ci3.googleusercontent.com/meips/ADKq_NaOtf9BqPWhpCGnlCGZlDzA80xx2KoKDtiBNkOiu0pxJL3nppSdW0T7hdoJNEb4NYNp0bwnOv8SyK3Pi0XMAElBadlkrQr6aV7k2dxl4Y2-9XjbgU6cBUJXc65FhzV7BQpioDyL54_4LA3ulsKDF6XBBHjlZFcyFB1ivjGKr2_bBMZLj4IOgXRZfScbj_mqQ0dyXA-zGjIuy0_4nsUygS1K_CR3shWWB4NJ8V6Ds5shyZ_-mhtKatC3Aoyt5Q-T-RQfzW-HGSN8JEmZMeeQRdaNhq-ZX-kVmlDfAJs9IaypChDPE38T98NYQa_3ISoYiR7aqt4=s0-d-e1-ft#https://substackcdn.com/image/fetch/$s_!Tdic!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fba5595e6-7dfd-48e1-be7f-9d98b44c4b37_1617x774.png)|

pm-codex then checked engineer-claude’s report against the spec and marked it ready for review. Its check covered the report, not the diff. My teammate reviewed the code itself and signed off.

|   |
|---|
|![](https://ci3.googleusercontent.com/meips/ADKq_NYtfTpwt9Xd4nYZxqSiHC2m9wQeFMohJKKTaXz9Nq6u--YTJwK2jrmhT8hCJ1OqPAx-g4DxKqLhNgnzGFTDoYxLsYfzjyFsigExOT3HsFWpYUyGwK4s-MztakHudnHOdVnlwyErlGVBbFZkCJlCl9q3NEqth63PZn7zY26uqvWZ6v-CHJtbZSOd3xa_woNlPLizCx9Tio5gOlAmP2WDCaqR6eIqL_sgtLlmREulu3xgn-z2JHu4PUG7cNX6tyPdh_G9OW3O8hH_WBL27tXtD6Swqa46IXHSRFu2OJN572iBWVBJMaLR2NELLdrSMjSms2ONyh8=s0-d-e1-ft#https://substackcdn.com/image/fetch/$s_!TSs_!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fddca1c69-cefc-47b6-800f-e5d070b6c55b_1200x465.png)|

Here’s the whole thread end to end.

|   |
|---|
|![](https://ci3.googleusercontent.com/meips/ADKq_NaSU9gsI-Gin9YmBMy1waCxtNY6Ih8TXdQasHcucs67QLsRV7sZheLIDGd2GME1yK_NgWbmj1VBH1FGpqfOdcpMblfoqfAZwCk29Udytr3uM0tK7wTBxEW9sPAKDgiJttdY9nbzdvubPDmXyks2zOBujnIJkqKxfd9phjdjBMh_WsodV0p5_AXMuKJBdHjIOso0dqfCoBsN08H2tGfYDHdU9YiNbot5ORbkBz_Wr8uZS5wo5kUUD4ZilqvcCFgv_vsMF6ughoh1bgFqMmfvcgAhTvbT2M9BNoJ5ABeSOW6oq4awg-hchA9uvutJZBaNivKmwoTG=s0-d-e1-ft#https://substackcdn.com/image/fetch/$s_!7i2h!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe16700b7-81c8-40b6-8fc5-fd31a7f6d433_2752x1536.png)|

#### Try it yourself

The agent in the Fortune 50 incident had valid access and a real problem to fix. What it didn’t have was a person in the conversation when it reached a decision that wasn’t its to make.

Our demo hit the same moment when pm-codex reached the scope question. This time a person was in the room to make the call, and the agents did the rest of the work.

My teammate and we each brought our own agent into the room, and neither of us had to pass a single message between them.

Alook is fully open source under Apache-2.0, so you can see the full implementation and try it yourself.

​[**You can find their GitHub repo here →**](https://fff97757.click.kit-mail3.com/5qup9o6x2xs7h0n0v99h6h99gwz2pcnh3x0vv/owhkhqhg3kz0x3tvhr/aHR0cHM6Ly9naXRodWIuY29tL2Fsb29rYWkvYWxvb2s=)​

![👉](https://fonts.gstatic.com/s/e/notoemoji/17.0/1f449/72.png) Over to you: When your coding agent hits a product decision, does it ask someone on the team, or decide on its own?