# Snort Alert Triage with Wazuh and Gemini

This CENG374 lab demonstrates how an administrator can turn a network IDS alert into a short triage note. Snort detected controlled ICMP traffic, Wazuh recorded the event under rule `100110` at level `5`, and a custom Wazuh integration automatically generated a summary with Gemini 3.1 Flash-Lite. The [alert](examples/alert.json) and [summary](examples/gemini-summary.json) share the anonymized identifier `lab-event-001`.

## Architecture

```text
Controlled ICMP traffic → pfSense / Snort → syslog → Wazuh
                                                     ↓
                                           custom-gemini
                                                     ↓
                                       Gemini → local JSONL log
```

The Windows and Wazuh VMs run on an isolated VirtualBox internal network. The lab used Wazuh 4.14.11 and Python 3.9 on the Wazuh VM. The Python code uses the standard library. It sends Gemini four fixed metadata fields: event source, Wazuh rule ID, rule level, and event type. Raw log text, IP addresses, event IDs, and timestamps stay local. The integration writes its result to `/var/ossec/logs/gemini-summary.jsonl` and records API failures separately from successful summaries in that log.

- [`src/defender/agent.py`](src/defender/agent.py) filters alert metadata, makes a local triage decision, and requests the summary.
- [`src/defender/custom-gemini`](src/defender/custom-gemini) receives one Wazuh alert file and writes the local JSONL record.
- [`examples/`](examples/) contains the anonymized evidence and a Wazuh integration configuration example.

## Verify the example offline

From the repository root, run:

```text
python src/defender/agent.py --alert examples/alert.json --preview
```

The result should include `lab-event-001`, `wazuh_rule_id` `100110`, `wazuh_level` `5`, and `decision` `record_test`. Preview mode works without an API key or internet connection.

## Run in an existing Wazuh lab

1. Use an existing Wazuh manager receiving Snort alerts and verify that it identifies the lab test with rule `100110`. The configuration example filters for that rule.
2. Place `custom-gemini` and `agent.py` together in `/var/ossec/integrations/`. Set ownership to `root:wazuh`, give the launcher mode `0750`, and give the Python module mode `0640`.
3. Store the API key on the manager in `/var/ossec/etc/gemini-api.key` with owner `root:wazuh` and mode `0640`. Ensure the `wazuh` service account can append to `/var/ossec/logs/gemini-summary.jsonl`. Keep the key and the generated log outside the repository.
4. Back up `ossec.conf`, add the [example integration block](examples/wazuh-integration.xml) inside `<ossec_config>`, and validate it with `/var/ossec/bin/wazuh-integratord -t` before restarting `wazuh-manager`.
5. Repeat the controlled ICMP lab test. Use the Wazuh event ID to match the alert with the `alert_id` in the local JSONL log. A populated `summary` is the evidence for successful automatic summarization.

The published example documents detection, alert forwarding, and summarization for this controlled test. It does not establish packet blocking, a detection rate, or benchmark performance. The example replaces the original event ID, omits the exact timestamp and network addresses, and retains only the Snort test signature needed for the offline preview. The Gemini prose is transcribed from the matching successful log record.

[Wazuh integration configuration reference](https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/integration.html)
