On my Whittle desktop PC, I have RCAIDE-LEADS installed from source (Method 2 on https://www.docs.rcaide.leadsresearchgroup.com/install.html).
Because this is the development version, at the time of writing of this README (07.07.2025), neither Tutorial_03_turboprop_aircraft.py nor Tutorial_25_V_n_diagram.py
ran. On my Whittle laptop, I have RCAIDE-LEADS installed using pip (Method 1 on https://www.docs.rcaide.leadsresearchgroup.com/install.html),
where Tutorial_03_turboprop_aircraft.py ran flawlessly as-was, and Tutorial_25_V_n_diagram.py merely needed a change of rel_path and copy-pasting the
contents of the RCAIDE_LEADS/VnV/ folder from github which did not come with the pip-installable package. Therefore, to run those tutorials,
use the laptop which has the latest stable version of RCAIDE-LEADS installed, but use the desktop for transferring code to Flydrogen.