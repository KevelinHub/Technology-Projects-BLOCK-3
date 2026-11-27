# Detecting Suspicious Activity

## Objective

Learn about **detective security controls**.

---

## Step 1 – View authentication logs

```bash
sudo  journalctl -u ssh -n --no-pager
```

## Step 2 – Search for login attempts
```bashog
sudo  journalctl -u ssh -n --no-pager | grep -1 'failed password' 
```

## Step 3 – View recent logins
```bash
sudo  journalctl -u ssh -n --no-pager | grep -1 'accept' | tail -n 10
```

## Questions
- What information appears in authentication logs?
- Why are logs important in cybersecurity?
- What might indicate suspicious activity?


## Deliverables
Include screenshots of:
- authentication logs
- failed login search results
