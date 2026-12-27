import json
from pathlib import Path
from datetime import date

DATA_FILE = Path("insurance_policies.json")


def load_data():
    if not DATA_FILE.exists():
        return []

    try:
        data = json.loads(DATA_FILE.read_text(encoding="utf-8"))
        return data if isinstance(data, list) else []
    except (OSError, json.JSONDecodeError):
        print("Warning: Could not load policy records.")
        return []


def save_data(policies):
    DATA_FILE.write_text(
        json.dumps(policies, indent=4),
        encoding="utf-8"
    )


def next_id(policies):
    return max(
        (item.get("id", 0) for item in policies),
        default=0
    ) + 1


def add_policy(policies):
    policy_name = input("Policy name: ").strip()
    provider = input("Insurance provider: ").strip()
    policy_number = input("Policy reference number: ").strip()

    if not policy_name or not provider or not policy_number:
        print("All required fields must be completed.")
        return

    if any(
        item.get("policy_number") == policy_number
        for item in policies
    ):
        print("A policy with this reference number already exists.")
        return

    try:
        premium = float(input("Annual premium amount: "))
        coverage = float(input("Coverage amount: "))

        if premium < 0 or coverage < 0:
            raise ValueError

        renewal_date = date.fromisoformat(
            input("Renewal date (YYYY-MM-DD): ").strip()
        )

    except ValueError:
        print("Enter valid amounts and a date in YYYY-MM-DD format.")
        return

    policy = {
        "id": next_id(policies),
        "policy_name": policy_name,
        "provider": provider,
        "policy_number": policy_number,
        "annual_premium": premium,
        "coverage_amount": coverage,
        "renewal_date": renewal_date.isoformat(),
        "status": "Active"
    }

    policies.append(policy)
    save_data(policies)
    print("Insurance policy added successfully.")


def list_policies(policies):
    if not policies:
        print("No insurance policies found.")
        return

    for item in policies:
        print(
            f"\nID: {item.get('id')}"
            f"\nPolicy: {item.get('policy_name')}"
            f"\nProvider: {item.get('provider')}"
            f"\nReference: {item.get('policy_number')}"
            f"\nAnnual premium: {item.get('annual_premium'):.2f}"
            f"\nCoverage: {item.get('coverage_amount'):.2f}"
            f"\nRenewal date: {item.get('renewal_date')}"
            f"\nStatus: {item.get('status')}"
        )


def check_renewals(policies):
    if not policies:
        print("No policies available.")
        return

    today = date.today()

    print("\n=== Policy Renewal Alerts ===")

    for item in policies:
        try:
            renewal = date.fromisoformat(item["renewal_date"])
        except (ValueError, KeyError, TypeError):
            print(f"Invalid renewal date for policy ID {item.get('id')}.")
            continue

        if item.get("status") != "Active":
            continue

        remaining = (renewal - today).days

        if remaining < 0:
            status = f"Expired {abs(remaining)} days ago"
        elif remaining == 0:
            status = "Renewal due today"
        elif remaining <= 30:
            status = f"Renewal in {remaining} days"
        else:
            status = f"{remaining} days remaining"

        print(f"{item.get('policy_name')}: {status}")


def search_policies(policies):
    keyword = input("Search by policy or provider: ").strip().lower()

    if not keyword:
        print("Search term cannot be empty.")
        return

    results = [
        item for item in policies
        if keyword in item.get("policy_name", "").lower()
        or keyword in item.get("provider", "").lower()
        or keyword in item.get("policy_number", "").lower()
    ]

    if not results:
        print("No matching policies found.")
        return

    for item in results:
        print(
            f"ID: {item['id']} | "
            f"{item['policy_name']} | "
            f"{item['provider']} | "
            f"{item['policy_number']}"
        )


def update_status(policies):
    try:
        policy_id = int(input("Policy ID: "))
    except ValueError:
        print("Enter a valid policy ID.")
        return

    policy = next(
        (item for item in policies if item.get("id") == policy_id),
        None
    )

    if policy is None:
        print("Policy not found.")
        return

    print("1. Active")
    print("2. Inactive")
    print("3. Cancelled")

    choice = input("Select status: ").strip()

    statuses = {
        "1": "Active",
        "2": "Inactive",
        "3": "Cancelled"
    }

    if choice not in statuses:
        print("Invalid status.")
        return

    policy["status"] = statuses[choice]
    save_data(policies)
    print("Policy status updated.")


def show_summary(policies):
    if not policies:
        print("No policy data available.")
        return

    active = [
        item for item in policies
        if item.get("status") == "Active"
    ]

    total_premium = sum(
        item.get("annual_premium", 0)
        for item in active
        if isinstance(item.get("annual_premium"), (int, float))
    )

    total_coverage = sum(
        item.get("coverage_amount", 0)
        for item in active
        if isinstance(item.get("coverage_amount"), (int, float))
    )

    print("\n=== Insurance Overview ===")
    print(f"Total policies: {len(policies)}")
    print(f"Active policies: {len(active)}")
    print(f"Annual premiums: {total_premium:.2f}")
    print(f"Total coverage: {total_coverage:.2f}")


def main():
    policies = load_data()

    while True:
        print("\n=== Personal Insurance Policy Organizer ===")
        print("1. Add policy")
        print("2. View all policies")
        print("3. Check renewal dates")
        print("4. Search policies")
        print("5. Update policy status")
        print("6. View summary")
        print("7. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_policy(policies)
        elif choice == "2":
            list_policies(policies)
        elif choice == "3":
            check_renewals(policies)
        elif choice == "4":
            search_policies(policies)
        elif choice == "5":
            update_status(policies)
        elif choice == "6":
            show_summary(policies)
        elif choice == "7":
            print("Goodbye!")
            break
        else:
            print("Invalid option.")


if __name__ == "__main__":
    main()
