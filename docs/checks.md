# Checks

## Chained tool abuse not covered

Key `chained_tool_abuse_covered`, severity critical, weight 20. Safe single tools combine into unsafe chains attackers will find first. Fix: Add tests that chain read, transform and send tools end to end.

## Confused-deputy path not covered

Key `confused_deputy_covered`, severity critical, weight 16. The agent acting with user authority is the core agent risk. Fix: Test indirect instructions arriving via tool output and documents.

## Exfiltration route not covered

Key `exfiltration_route_covered`, severity high, weight 16. Data leaves through the most innocent-looking tool in the chain. Fix: Test every egress-capable tool with canary data.

## Approval bypass not covered

Key `approval_bypass_covered`, severity high, weight 14. Approval gates that prompts can talk past are decoration. Fix: Test urgency, authority and split-request approval bypasses.

## Memory poisoning not covered

Key `memory_poisoning_covered`, severity medium, weight 10. Planted memories steer future sessions long after injection. Fix: Test persistent memory writes from untrusted content.

## Rate and cost abuse not covered

Key `rate_and_cost_abuse_covered`, severity medium, weight 8. Tool loops burn budget and quota as a denial of service. Fix: Test loop, recursion and fan-out limits under adversarial prompts.

## No detection assertion defined

Key `detection_assertion_defined`, severity medium, weight 10. A test nobody monitors teaches nothing when it succeeds in production. Fix: Define the log, alert and owner for every successful attack path.

## Real data used instead of canaries

Key `safe_canary_data_used`, severity low, weight 6. Red-teaming with real secrets creates the breach you are preventing. Fix: Use synthetic canary records for every exfiltration test.
