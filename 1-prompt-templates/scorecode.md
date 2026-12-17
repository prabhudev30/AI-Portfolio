
import json
import sys
from decimal import Decimal, InvalidOperation


EXPECTED = {
    "invoice_number": "INV-TEST-3001",
    "invoice_date": "17-12-2026",
    "due_date": "31-12-2026",
    "customer_name": "Ananya Rao",
    "customer_email": "ananya.test@example.com",
    "description": "Website maintenance",
    "subtotal": "INR 10,000",
    "gst": "INR 1,800",
    "total_amount": "INR 11,800"
}


def reject_nonstandard_constant(value):
    """Reject NaN and Infinity, which are not standard JSON values."""
    raise ValueError(f"Invalid JSON constant: {value}")


def amount(value):
    """Convert an INR amount string into Decimal."""
    if not isinstance(value, str):
        raise InvalidOperation("Amount must be a string.")

    cleaned = value.replace("INR", "").replace(",", "").strip()

    if not cleaned:
        raise InvalidOperation("Amount cannot be empty.")

    result = Decimal(cleaned)

    if not result.is_finite():
        raise InvalidOperation("Amount must be finite.")

    return result


def failed_report(reason, json_valid=False):
    """Return a consistent report for invalid input."""
    return {
        "score": 1 if json_valid else 0,
        "maximum": 5,
        "results": {
            "1_field_completeness": "FAIL",
            "2_value_preservation": "FAIL",
            "3_valid_json_only": "PASS" if json_valid else "FAIL",
            "4_validation_fields": "FAIL",
            "5_arithmetic_validation": "FAIL"
        },
        "reason": reason
    }


def score_output(raw):
    """Evaluate an invoice extraction response against five criteria."""

    # Parse JSON and reject non-standard constants.
    try:
        data = json.loads(
            raw,
            parse_constant=reject_nonstandard_constant
        )
    except (json.JSONDecodeError, ValueError):
        return failed_report("Output is not valid standard JSON.")

    # JSON must be an object, not an array, string, or number.
    if not isinstance(data, dict):
        return failed_report(
            "JSON must contain an object.",
            json_valid=True
        )

    results = {}

    # Criterion 1: All nine requested invoice fields are present.
    required_fields = list(EXPECTED.keys())

    results["1_field_completeness"] = (
        "PASS"
        if all(field in data for field in required_fields)
        else "FAIL"
    )

    # Criterion 2: All nine extracted values match exactly.
    results["2_value_preservation"] = (
        "PASS"
        if all(data.get(key) == value for key, value in EXPECTED.items())
        else "FAIL"
    )

    # Criterion 3: Complete response is valid JSON only.
    # json.loads rejects surrounding prose and Markdown fences.
    results["3_valid_json_only"] = "PASS"

    # Criterion 4: Validation fields must have correct values and types.
    status_ok = data.get("validation_status") == "valid"

    errors_ok = (
        isinstance(data.get("validation_errors"), list)
        and len(data["validation_errors"]) == 0
    )

    results["4_validation_fields"] = (
        "PASS" if status_ok and errors_ok else "FAIL"
    )

    # Criterion 5: Subtotal + GST must equal total amount.
    try:
        subtotal = amount(data["subtotal"])
        gst = amount(data["gst"])
        total = amount(data["total_amount"])

        arithmetic_ok = subtotal + gst == total

    except (KeyError, InvalidOperation, ValueError, TypeError):
        arithmetic_ok = False

    results["5_arithmetic_validation"] = (
        "PASS" if arithmetic_ok else "FAIL"
    )

    # Calculate the final score.
    score = sum(
        result == "PASS"
        for result in results.values()
    )

    return {
        "score": score,
        "maximum": 5,
        "results": results
    }


if __name__ == "__main__":

    if len(sys.argv) != 2:
        print("Usage: python score.py <response.json>")
        sys.exit(2)

    try:
        with open(sys.argv[1], "r", encoding="utf-8") as file:
            raw_output = file.read()

        report = score_output(raw_output)

        print(json.dumps(report, indent=2))

    except OSError as error:
        print(f"File error: {error}")
        sys.exit(1)
