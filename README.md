# Smart IP Planner

**English** · [Русский](README.ru.md) · [Open in Streamlit](https://smart-ip-planner.streamlit.app/)

Plan IPv4 subnets from device counts and growth reserves. This educational app sizes each VLAN, maps free ranges and checks which departments will outgrow their current blocks.

[Subnet allocation](smart_ip_planner/core/allocator.py) · [Diagnostics](smart_ip_planner/core/diagnostics.py) · [Tests](smart_ip_planner/tests/test_acceptance.py)

## Try it

Load **Шағын кеңсе** (small office). Keep `192.168.1.0/24`, VLSM and the 20% reserve. Calculate the plan for 40, 20, 10, 5 and 8 devices. Open network analytics to compare the two allocation methods. The interface supports Kazakh and Russian.

## Examples

### Where the free space is

VLSM sizes each subnet separately. The [five VLANs](assets/screenshots/subnets.jpg) occupy **144 of 256 addresses**. The three grey blocks hold 112 free addresses. The largest is `192.168.1.192/26`.

![Address map with five allocated subnets and three free ranges](assets/screenshots/address-map.jpg)

### Variable vs. fixed subnet masks

FLSM gives each department a /26. Five equal blocks need **320 addresses**, so the /24 produced a partial plan. Recalculating with `192.168.0.0/23` fit all five. VLSM used 176 fewer addresses in this example.

![Charts showing device counts and 144 versus 320 allocated addresses](assets/screenshots/vlsm-vs-flsm.jpg)

### What changes at +50%

Set the same growth rate for every department. IT grows from 40 to 60 devices and fits its capacity of 61. Administration needs 30 addresses with 29 available. Accounting needs 15 with 13 available. That leaves a **three-address shortfall across two existing subnets**.

![Growth simulation showing two departments that need larger blocks](assets/screenshots/growth.jpg)

### Checking an undersized network

The [original /24 passed two checks](assets/screenshots/validation.jpg). In manual diagnostics, keep the subnets and change only the base to `192.168.1.0/25`. The final /28 falls outside it (NET-003) and the pool is **16 addresses short** (NET-005).

![Manual checks identifying a subnet outside the pool and insufficient address space](assets/screenshots/insufficient-pool.jpg)

## Limitations

Growth is a user-defined scenario. The simulator uses arithmetic without a predictive model. Diagnostics check the supplied plan only. The app does not scan a live network or configure equipment.

## Technology

| Technology | Role |
| --- | --- |
| Python · ipaddress | Size IPv4 subnets, check CIDR boundaries and simulate growth. |
| Streamlit · pandas | Edit departments and VLANs, review the plan and run checks. |
| Plotly | Map address ranges and compare capacity across methods. |
| SQLite · openpyxl | Store project records and generate Excel workbooks. |

## Run and deploy

Use Python 3.12 in a virtual environment. From the repository root run

```bash
python -m pip install -r smart_ip_planner/requirements.txt
python -m streamlit run smart_ip_planner/streamlit_app.py
```

For [Streamlit Community Cloud](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/deploy), choose `ayobkz/smart-ip-planner`, branch `main`, and main file `smart_ip_planner/streamlit_app.py`. **No secrets are required.** The optional environment variable `SMART_IP_PLANNER_DB` sets the SQLite file path.

Use synthetic data in the public demo. Saved projects share a local database and may disappear when the instance restarts. Export JSON to keep a copy. See the [application guide](smart_ip_planner/README.md) for tests, project files and export formats.
