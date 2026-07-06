from datetime import datetime, timedelta

# Calculating tomorrow's date
today = datetime.now()
tomorrow_date = (today + timedelta(days=1)).strftime('%B %d, %Y')

# Expected high temperature for July 7, 2026, in Maryland City, MD
expected_temp = "86°F"

print(f"Tomorrow's Date: {tomorrow_date}")
print(f"Expected temperature for tomorrow: {expected_temp}")
