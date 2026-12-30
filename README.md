![Santiago Rotczyn — Full-stack engineer and AI coding agent evaluator based in Buenos Aires, Argentina](https://raw.githubusercontent.com/rotczyn/rotczyn/main/profile/route.svg)

[LinkedIn](https://www.linkedin.com/in/rotczyn/) · [Email](mailto:santiagorotczyn@gmail.com) · English C1 · Native Spanish · Open to remote work

I build web applications and evaluate how well AI coding agents turn requirements into working software. I’ve worked in software engineering since 2020, from industrial systems to public services and games.

## Evaluating AI through games

At **Revelo**, I developed **16 playable prototypes in two months** with AI coding agents. I turn game design documents into prompts, play through each build, and use acceptance criteria to check what changed across iterations.

One question I keep coming back to is whether a fix holds up the second time a player performs an action.

<details>
<summary><strong>Sample evaluation · Can a player collect the same reward twice?</strong></summary>

### Design rule

A player earns 10 coins the first time they reach a checkpoint. Restarting from that checkpoint preserves the balance. Starting a new run resets both the balance and the checkpoint.

### Test plan

| Action | Expected result |
| --- | --- |
| Start a run and cross the checkpoint | The balance changes from 0 to 10. The reward appears once. |
| Walk back and cross it again | The balance stays at 10. No reward appears. |
| Restart from the checkpoint and move across it | The balance stays at 10, including on the first frame after restart. |
| Start a new run and cross the checkpoint | The balance starts at 0 and reaches 10. The reward appears again. |

### Example feedback to the agent

> Restarting at the checkpoint brings the balance to 20 before I move. Walking back across it during normal play works correctly. Preserve the claimed reward when restoring a checkpoint, and clear it only when a new run starts. Keep the first reward animation intact.

**Pass criteria** · All four checks must pass. I compare the visible counter with the amount the player can actually spend to catch fixes that only change the display.

</details>

## Engineering work

**Infostore Solutions · Full-stack development**  
I build public-service applications that take requests from submission through review, payment, and approval. My work spans role-based workflows, REST integrations, reporting, and map-based interfaces.

**IQ Safe · Connected devices**  
I build the software connecting embedded devices to a Flutter app through MQTT and cloud APIs. I focus on device pairing, local control, and how the system behaves when connectivity drops.

**CivicWire / BNO News · Backend development**  
I led backend development for a social platform, building authentication, API middleware, and data models with Node.js, Express, and MongoDB.

## Tools I work with

| Area | Technologies |
| --- | --- |
| Web | TypeScript, JavaScript, React, Next.js, Vue |
| APIs | Node.js, Express, PHP, Laravel, Python, FastAPI |
| Data & infrastructure | PostgreSQL, MySQL, MongoDB, Docker, AWS |
| Mobile & devices | Flutter, MQTT, ESP32 |
