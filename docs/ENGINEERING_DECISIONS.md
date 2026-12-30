# Who may move a booking?

A manager can confidently report that a microscope has failed while still being unsure about a replacement slot. Recording the outage and approving the new schedule are separate decisions.

| Risk | Design choice | What to inspect |
|---|---|---|
| A plausible sentence proposes an impossible move | Use the scheduling engine for constraints and the language layer for requests | [Engine tests](../tests/test_engine.py) |
| A proposal is mistaken for consent | Ask for explicit confirmation before applying a plan | [Confirmation screen](screenshots/_shot_4_elicit.png) |
| Another booking changes during review | Check the schedule version again when applying the plan | [Stale-plan test](../tests/test_server.py) |
| A researcher sees another person's booking details | Give the researcher a restricted view of the board | [Researcher view](screenshots/_shot_6_wang_after.png) |

## A test a facility manager could run

On a fresh local board, report the outage, cancel the first proposal and compare the blocked bookings with the proposed changes. Ask a second person to explain which action recorded the outage and which action moved the bookings. Record whether they can distinguish the two without help. This is a proposed walkthrough. The automated tests cannot establish time saved by a facility or usability on a physical voice device.
