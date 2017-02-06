Welcome to the fastc wiki!

`channels.json` - holds the info needed to generate asterisk config and dialplan related to voice channels

```
{
        "dongles": {
                "airtel1": { // name
                        "imei": "352324524524352",
                        "imsi": "642343423245245",
                        "name": "airtel1",  
                        "number": "+255686442266",
                        "rx-gain": 2,
                        "tx-gain": 4,
                        "label": "Displayed instead of number from SIM (if specified)",
                        "sms_out": "own" | "any" | "disabled",
                        "calls_out": "own" | "any" | "disabled"
                }
        },
        "sip": {},
        "defaultSms": "airtel1"
}
```