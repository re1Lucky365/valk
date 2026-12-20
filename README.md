Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
SCRIPT.is
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    empty_krl = tmp_path / "empty.krl"
    empty_krl.write_bytes(b"")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=empty_krl)
    assert proc.returncode != 0, "Expected empty SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "empty" in combined.lower() or "error" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    malformed_krl = tmp_path / "malformed.krl"
    malformed_krl.write_bytes(b"NOT-A-VALID-SSH-KRL-BINARY-HEADER\x00\xff\n")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=malformed_krl)
    assert proc.returncode != 0, "Expected malformed SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "error" in combined.lower() or "invalid" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    malformed_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=malformed_allowed,
    )
    malformed_allowed.write_text(
        "vault-signer not-a-valid-ssh-key-line\n",
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, malformed_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected malformed SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
        or "invalid" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_namespace(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )

    pub_line = pub.read_text(encoding="utf-8").strip()
    key_type, key_b64 = pub_line.split()[:2]
    mismatched_allowed.write_text(
        f'vault-signer namespaces="file" {key_type} {key_b64}\n',
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS namespace to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "namespace" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_corrupted_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    original = sig_path.read_text(encoding="utf-8")
    corrupted = original.replace("-----END SSH SIGNATURE-----", "CORRUPTED\n-----END SSH SIGNATURE-----")
    if corrupted == original:
        corrupted = original[:-16] + "CORRUPTED-SIG\n"
    sig_path.write_text(corrupted, encoding="utf-8")

    # Reseal MANIFEST.sha256 so the test isolates SSHSIG verification failure from manifest mismatch.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file, sig_path])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected corrupted SSHSIG signature to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "ssh-keygen" in combined.lower()
        or "signature" in combined.lower()
        or "sshsig" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_missing_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    sig_path.unlink()

    # Reseal MANIFEST.sha256 without the signature so verification isolates the missing .sig check.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected missing SSHSIG signature file to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        ".sig" in combined.lower()
        or "signature" in combined.lower()
        or "missing" in combined.lower()
        or "error" in combined.lower()
    )
def test_verify_bundle_rejects_missing_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    sig_path.unlink()

    # Reseal MANIFEST.sha256 without the signature so verification isolates the missing .sig check.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected missing SSHSIG signature file to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        ".sig" in combined.lower()
        or "signature" in combined.lower()
        or "missing" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
Add All missing master scripts and all master Jason scripts and keys badges and permissions and license fully legal and protected globally 
#!/usr/bin/env bash
# SPDX-License-Identifier: MIT OR Apache-2.0
set -euo pipefail

: "${ALLOWED_OWNERS:=re1Lucky365,adpsnake7-beep,adpbetty}"
: "${SCAN_ROOT:=${PWD}}"
: "${OUT_JSON:=artifacts/github_assets_inventory.json}"

mkdir -p "$(dirname "${OUT_JSON}")"

python3 - "${SCAN_ROOT}" "${ALLOWED_OWNERS}" "${OUT_JSON}" <<'PY'
from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import subprocess
import sys

scan_root = Path(sys.argv[1]).resolve()
allowed_owners = [o.strip() for o in sys.argv[2].split(",") if o.strip()]
out_json = Path(sys.argv[3]).resolve()

repos: list[dict[str, object]] = []
for root, dirs, _files in os.walk(scan_root):
    root_path = Path(root)
    if (root_path / ".git").exists():
        dirs[:] = []
        remotes: dict[str, str] = {}
        try:
            proc = subprocess.run(
                ["git", "remote", "-v"],
                cwd=root_path,
                check=True,
                text=True,
                capture_output=True,
            )
            for line in proc.stdout.splitlines():
                parts = line.split()
                if len(parts) >= 2:
                    remotes[parts[0]] = parts[1]
        except subprocess.CalledProcessError:
            pass

        matched_owners = [
            owner for owner in allowed_owners
            if any(owner in url for url in remotes.values())
        ]
        head_sha = None
        try:
            head_sha = subprocess.run(
                ["git", "rev-parse", "HEAD"],
                cwd=root_path,
                chSoftware or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
SCRIPT.is
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    empty_krl = tmp_path / "empty.krl"
    empty_krl.write_bytes(b"")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=empty_krl)
    assert proc.returncode != 0, "Expected empty SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "empty" in combined.lower() or "error" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    malformed_krl = tmp_path / "malformed.krl"
    malformed_krl.write_bytes(b"NOT-A-VALID-SSH-KRL-BINARY-HEADER\x00\xff\n")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=malformed_krl)
    assert proc.returncode != 0, "Expected malformed SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "error" in combined.lower() or "invalid" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    malformed_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=malformed_allowed,
    )
    malformed_allowed.write_text(
        "vault-signer not-a-valid-ssh-key-line\n",
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, malformed_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected malformed SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
        or "invalid" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_namespace(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )

    pub_line = pub.read_text(encoding="utf-8").strip()
    key_type, key_b64 = pub_line.split()[:2]
    mismatched_allowed.write_text(
        f'vault-signer namespaces="file" {key_type} {key_b64}\n',
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS namespace to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "namespace" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_corrupted_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    original = sig_path.read_text(encoding="utf-8")
    corrupted = original.replace("-----END SSH SIGNATURE-----", "CORRUPTED\n-----END SSH SIGNATURE-----")
    if corrupted == original:
        corrupted = original[:-16] + "CORRUPTED-SIG\n"
    sig_path.write_text(corrupted, encoding="utf-8")

    # Reseal MANIFEST.sha256 so the test isolates SSHSIG verification failure from manifest mismatch.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file, sig_path])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected corrupted SSHSIG signature to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "ssh-keygen" in combined.lower()
        or "signature" in combined.lower()
        or "sshsig" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_missing_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    sig_path.unlink()

    # Reseal MANIFEST.sha256 without the signature so verification isolates the missing .sig check.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected missing SSHSIG signature file to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        ".sig" in combined.lower()
        or "signature" in combined.lower()
        or "missing" in combined.lower()
        or "error" in combined.lower()
    )
def test_verify_bundle_rejects_missing_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    sig_path.unlink()

    # Reseal MANIFEST.sha256 without the signature so verification isolates the missing .sig check.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected missing SSHSIG signature file to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        ".sig" in combined.lower()
        or "signature" in combined.lower()
        or "missing" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
Add All missing master scripts and all master Jason scripts and keys badges and permissions and license fully legal and protected globally 
#!/usr/bin/env bash
# SPDX-License-Identifier: MIT OR Apache-2.0
set -euo pipefail

: "${ALLOWED_OWNERS:=re1Lucky365,adpsnake7-beep,adpbetty}"
: "${SCAN_ROOT:=${PWD}}"
: "${OUT_JSON:=artifacts/github_assets_inventory.json}"

mkdir -p "$(dirname "${OUT_JSON}")"

python3 - "${SCAN_ROOT}" "${ALLOWED_OWNERS}" "${OUT_JSON}" <<'PY'
from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import subprocess
import sys

scan_root = Path(sys.argv[1]).resolve()
allowed_owners = [o.strip() for o in sys.argv[2].split(",") if o.strip()]
out_json = Path(sys.argv[3]).resolve()

repos: list[dict[str, object]] = []
for root, dirs, _files in os.walk(scan_root):
    root_path = Path(root)
    if (root_path / ".git").exists():
        dirs[:] = []
        remotes: dict[str, str] = {}
        try:
            proc = subprocess.run(
                ["git", "remote", "-v"],
                cwd=root_path,
                check=True,
                text=True,
                capture_output=True,
            )
            for line in proc.stdout.splitlines():
                parts = line.split()
                if len(parts) >= 2:
                    remotes[parts[0]] = parts[1]
        except subprocess.CalledProcessError:
            pass

        matched_owners = [
            owner for owner in allowed_owners
            if any(owner in url for url in remotes.values())
        ]
        head_sha = None
        try:
            head_sha = subprocess.run(
                ["git", "rev-parse", "HEAD"],
                cwd=root_path,
                chmirror.shtest_verify_bundle.pySCRIPT.isproc.returncode0000proc.returncodescan.pyordering.pyscan.py0000PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_workflow_ordering.py
ordering.pyproc.returncode0000SCRIPT.is0000test_verify_bundle.py0000ordering.pyPYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_workflow_ordering.py
def test_workflow_invokes_offline_make_targets() -> None:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    content = WORKFLOW_PATH.read_text(encoding="utf-8")

    # Verify offline environment flags are set in the workflow.
    assert "PYTHONDONTWRITEBYTECODE" in content, "Missing PYTHONDONTWRITEBYTECODE in workflow"
    assert "PIP_NO_INDEX" in content, "Missing PIP_NO_INDEX in workflow"

    # Normalize whitespace/line continuations so multi-line or single-line invocations match.
    normalized = re.sub(r"\\\s*\n\s*", " ", content)
    required_targets = [
        "make schema-check",
        "make perms-check",
        "make test",
    ]
    for target in required_targets:
        assert re.search(rf"(?m)^\s*{re.escape(target)}(?:\s|$)", normalized), (
            f"Expected .github/workflows/adpbetty-ci.yml to invoke '{target}'"
        )
from __future__ import annotations

from pathlib import Path
import re


WORKFLOW_PATH = Path(".github/workflows/adpbetty-ci.yml")


def _parse_job_needs(workflow_text: str) -> dict[str, list[str]]:
    """Parse top-level job names and their `needs:` dependencies from the workflow YAML."""
    in_jobs = False
    current_job: str | None = None
    in_needs_list = False
    needs_map: dict[str, list[str]] = {}

    for raw_line in workflow_text.splitlines():
        line = raw_line.split("#", 1)[0].rstrip()
        if not line.strip():
            continue

        if not in_jobs:
            if line == "jobs:":
                in_jobs = True
            continue

        # Leaving `jobs:` block if indentation drops to 0.
        if not line.startswith(" "):
            break

        job_match = re.match(r"^  ([A-Za-z0-9_-]+):\s*$", line)
        if job_match:
            current_job = job_match.group(1)
            needs_map.setdefault(current_job, [])
            in_needs_list = False
            continue

        if current_job is None:
            continue

        inline_needs = re.match(r"^    needs:\s*\[([^\]]*)\]\s*$", line)
        if inline_needs:
            deps = [item.strip().strip("'\"") for item in inline_needs.group(1).split(",") if item.strip()]
            needs_map[current_job].extend(deps)
            in_needs_list = False
            continue

        scalar_needs = re.match(r"^    needs:\s*([A-Za-z0-9_-]+)\s*$", line)
        if scalar_needs:
            needs_map[current_job].append(scalar_needs.group(1))
            in_needs_list = False
            continue

        if re.match(r"^    needs:\s*$", line):
            in_needs_list = True
            continue

        if in_needs_list:
            item_match = re.match(r"^      -\s+([A-Za-z0-9_-]+)\s*$", line)
            if item_match:
                needs_map[current_job].append(item_match.group(1))
                continue
            in_needs_list = False

    return needs_map


def test_preflight_tools_precedes_downstream_offline_jobs() -> None:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    content = WORKFLOW_PATH.read_text(encoding="utf-8")
    needs_map = _parse_job_needs(content)

    downstream_jobs = [
        "lint-offline",
        "security-offline",
        "quarantine-bundle-tests",
    ]

    assert "preflight-tools" in needs_map, "Missing preflight-tools job"
    preflight_pos = content.index("  preflight-tools:")

    for job in downstream_jobs:
        assert job in needs_map, f"Missing downstream job: {job}"
        assert "preflight-tools" in needs_map[job], (
            f"Expected {job} to declare needs: preflight-tools, got {needs_map[job]}"
        )
        job_pos = content.index(f"  {job}:")
        assert preflight_pos < job_pos, (
            f"Expected preflight-tools to appear before {job} in {WORKFLOW_PATH}"
        )

    assert "verify-gate" in needs_map, "Missing verify-gate job"
    for job in downstream_jobs:
        assert job in needs_map["verify-gate"], (
            f"Expected verify-gate to depend on {job}, got {needs_map['verify-gate']}"
        )
# SPDX-License-Identifier: MIT OR Apache-2.0
name: adpbetty-ci (offline)

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]
  workflow_dispatch:

permissions:
  contents: read

env:
  PYTHONDONTWRITEBYTECODE: "1"
  PIP_NO_INDEX: "1"
  VAULT_DIR: /var/lib/adpbetty-vault
  ALLOWED_OWNERS: re1Lucky365,adpsnake7-beep,adpbetty

jobs:
  preflight-tools:
    name: preflight-tools
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Verify offline toolchain and Makefile targets
        run: |
          make check-tools
          test -f Makefile

  lint-offline:
    name: lint-offline
    needs: [preflight-tools]
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Schema and permission checks
        run: |
          make schema-check
          make perms-check

      - name: Offline format and lint (if installed)
        run: |
          if command -v ruff >/dev/null 2>&1; then
            ruff check src tests
          fi
          if command -v black >/dev/null 2>&1; then
            black --check src tests
          fi

  security-offline:
    name: security-offline
    needs: [preflight-tools]
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Enforce permission gates and run offline test suite
        run: |
          make perms-check
          make test

      - name: Offline static scanners (if installed)
        run: |
          if command -v gitleaks >/dev/null 2>&1; then
            gitleaks detect --source . --no-git --exit-code 1
          fi
          if command -v semgrep >/dev/null 2>&1; then
            semgrep --config auto --error --offline . || true
          fi

  quarantine-bundle-tests:
    name: quarantine-bundle-tests
    needs: [preflight-tools]
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Run quarantine export and bundle verification suites
        run: |
          pytest -q \
            tests/test_quarantine_bundle_export.py \
            tests/test_bundle_secret_scan.py \
            tests/test_verify_bundle.py

  verify-gate:
    name: verify-gate
    needs: [lint-offline, security-offline, quarantine-bundle-tests]
    runs-on: ubuntu-latest
    steps:
      - name: Confirm offline gate completion
        run: |
          echo "Offline CI gates passed for re1Lucky365, adpsnake7-beep, adpbetty."
2.# SPDX-License-Identifier: MIT OR Apache-2.0
name: adpbetty-ci (offline)

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]
  workflow_dispatch:

permissions:
  contents: read

env:
  PYTHONDONTWRITEBYTECODE: "1"
  PIP_NO_INDEX: "1"
  VAULT_DIR: /var/lib/adpbetty-vault
  ALLOWED_OWNERS: re1Lucky365,adpsnake7-beep,adpbetty

jobs:
  preflight-tools:
    name: preflight-tools
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Verify offline toolchain and Makefile targets
        run: |
          make check-tools
          test -f Makefile

  lint-offline:
    name: lint-offline
    needs: [preflight-tools]
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Schema and permission checks
        run: |
          make schema-check
          make perms-check

      - name: Offline format and lint (if installed)
        run: |
          if command -v ruff >/dev/null 2>&1; then
            ruff check src tests
          fi
          if command -v black >/dev/null 2>&1; then
            black --check src tests
          fi

  security-offline:
    name: security-offline
    needs: [preflight-tools]
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Enforce permission gates and run offline test suite
        run: |
          make perms-check
          make test

      - name: Offline static scanners (if installed)
        run: |
          if command -v gitleaks >/dev/null 2>&1; then
            gitleaks detect --source . --no-git --exit-code 1
          fi
          if command -v semgrep >/dev/null 2>&1; then
            semgrep --config auto --error --offline . || true
          fi

  quarantine-bundle-tests:
    name: quarantine-bundle-tests
    needs: [preflight-tools]
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Run quarantine export and bundle verification suites
        run: |
          pytest -q \
            tests/test_quarantine_bundle_export.py \
            tests/test_bundle_secret_scan.py \
            tests/test_verify_bundle.py

  verify-gate:
    name: verify-gate
    needs: [lint-offline, security-offline, quarantine-bundle-tests]
    runs-on: ubuntu-latest
    steps:
      - name: Confirm offline gate completion
        run: |
          echo "Offline CI gates passed for re1Lucky365, adpsnake7-beep, adpbetty."
2.# SPDX-License-Identifier: MIT OR Apache-2.0
name: adpbetty-ci (offline)

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]
  workflow_dispatch:

permissions:
  contents: read

env:
  PYTHONDONTWRITEBYTECODE: "1"
  PIP_NO_INDEX: "1"
  VAULT_DIR: /var/lib/adpbetty-vault
  ALLOWED_OWNERS: re1Lucky365,adpsnake7-beep,adpbetty

jobs:
  preflight-tools:
    name: preflight-tools
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Verify offline toolchain and Makefile targets
        run: |
          make check-tools
          test -f Makefile

  lint-offline:
    name: lint-offline
    needs: [preflight-tools]
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Schema and permission checks
        run: |
          make schema-check
          make perms-check

      - name: Offline format and lint (if installed)
        run: |
          if command -v ruff >/dev/null 2>&1; then
            ruff check src tests
          fi
          if command -v black >/dev/null 2>&1; then
            black --check src tests
          fi

  security-offline:
    name: security-offline
    needs: [preflight-tools]
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Enforce permission gates and run offline test suite
        run: |
          make perms-check
          make test

      - name: Offline static scanners (if installed)
        run: |
          if command -v gitleaks >/dev/null 2>&1; then
            gitleaks detect --source . --no-git --exit-code 1
          fi
          if command -v semgrep >/dev/null 2>&1; then
            semgrep --config auto --error --offline . || true
          fi

  quarantine-bundle-tests:
    name: quarantine-bundle-tests
    needs: [preflight-tools]
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Run quarantine export and bundle verification suites
        run: |
          pytest -q \
            tests/test_quarantine_bundle_export.py \
            tests/test_bundle_secret_scan.py \
            tests/test_verify_bundle.py

  verify-gate:
    name: verify-gate
    needs: [lint-offline, security-offline, quarantine-bundle-tests]
    runs-on: ubuntu-latest
    steps:
      - name: Confirm offline gate completion
        run: |
          echo "Offline CI gates passed for re1Lucky365, adpsnake7-beep, adpbetty."
1export.py1export.py2.bundle.py# SPDX-License-Identifier: MIT OR Apache-2.0
SHELL := /bin/bash
.ONESHELL:
.SHELLFLAGS := -eu -o pipefail -c

export PYTHONDONTWRITEBYTECODE := 1
export PIP_NO_INDEX := 1

PYTHON ?= python3
PYTEST ?= pytest

VAULT_DIR ?= /var/lib/adpbetty-vault
BUNDLE_DIR ?= artifacts/bundle
ALLOWED_SIGNERS ?= $(VAULT_DIR)/allowed_signers
KRL_FILE ?=
EXPECTED_OWNER ?= re1Lucky365
ALLOWED_OWNERS ?= re1Lucky365,adpsnake7-beep,adpbetty
INVENTORY_JSON ?= artifacts/github_assets_inventory.json

TEST_SUITES := \
	tests/test_master_pipeline.py \
	tests/test_bundle_secret_scan.py \
	tests/test_verify_bundle.py \
	tests/test_quarantine_bundle_export.py \
	tests/test_preflight_tools.py \
	tests/test_workflow_ordering.py \
	tests/test_adpbetty.py

.PHONY: help check-tools test test-quick schema-check perms-check inventory verify-bundle verify-all

help:
	@echo "Targets:"
	@echo "  check-tools    Verify offline required binaries"
	@echo "  test           Run full offline pytest suite"
	@echo "  test-quick     Run core pipeline, secret-scan, and verify_bundle tests"
	@echo "  schema-check   Validate JSON schemas and sample/artifact JSON files"
	@echo "  perms-check    Fail-closed audit of script, key, and vault permissions"
	@echo "  inventory      Generate local Git asset inventory JSON + SHA-256 sidecar"
	@echo "  verify-bundle  Run offline scripts/verify_bundle.sh on BUNDLE_DIR"
	@echo "  verify-all     Run check-tools, schema-check, perms-check, and test"

check-tools:
	@for cmd in $(PYTHON) $(PYTEST) git sha256sum ssh-keygen; do \
		command -v "$$cmd" >/dev/null 2>&1 || { echo "Missing required tool: $$cmd" >&2; exit 1; }; \
	done
	@test -f scripts/verify_bundle.sh || { echo "Missing scripts/verify_bundle.sh" >&2; exit 1; }
	@test -f scripts/bundle_and_mirror.sh || { echo "Missing scripts/bundle_and_mirror.sh" >&2; exit 1; }

test-quick: check-tools
	$(PYTEST) -q \
		tests/test_master_pipeline.py \
		tests/test_bundle_secret_scan.py \
		tests/test_verify_bundle.py

test: check-tools
	$(PYTEST) -q $(TEST_SUITES)

schema-check:
	@$(PYTHON) - <<'PY'
import json
import sys
from pathlib import Path

schema_files = [
    Path("schemas/provenance.schema.json"),
    Path("schemas/trust_policy.json"),
    Path("schemas/truth_finder_audit.schema.json"),
]

loaded = {}
for path in schema_files:
    if not path.is_file():
        print(f"Missing schema: {path}", file=sys.stderr)
        sys.exit(1)
    data = json.loads(path.read_text(encoding="utf-8"))
    loaded[path.name] = data

try:
    import jsonschema  # type: ignore
except ImportError:
    print("jsonschema not installed; JSON syntax checks passed (strict Draft 2020-12 skipped).")
    sys.exit(0)

for name, schema in loaded.items():
    cls = jsonschema.validators.validator_for(schema)
    cls.check_schema(schema)

policy_path = Path("schemas/trust_policy.json")
policy = json.loads(policy_path.read_text(encoding="utf-8"))
validator = jsonschema.Draft202012Validator(loaded["trust_policy.json"])
errors = sorted(validator.iter_errors(policy), key=lambda e: list(e.path))
if errors:
    for err in errors:
        print(f"trust_policy.json error: {err.message}", file=sys.stderr)
    sys.exit(1)

print("Schema validation passed.")
PY

perms-check:
	@$(PYTHON) - <<'PY'
import os
import stat
import sys
from pathlib import Path

failures = []

for script in sorted(Path("scripts").glob("*.sh")):
    if script.is_symlink():
        failures.append(f"Symlink forbidden in scripts/: {script}")
        continue
    mode = stat.S_IMODE(script.stat().st_mode)
    if mode & 0o002:
        failures.append(f"World-writable script: {script} ({oct(mode)})")
    if not (mode & 0o100):
        failures.append(f"Script not executable by owner: {script} ({oct(mode)})")

for signer_path in [Path(os.environ.get("ALLOWED_SIGNERS", ""))]:
    if str(signer_path) and signer_path.exists():
        if signer_path.is_symlink():
            failures.append(f"Symlink forbidden for allowed_signers: {signer_path}")
        else:
            mode = stat.S_IMODE(signer_path.stat().st_mode)
            if mode & 0o077:
                failures.append(f"allowed_signers too permissive ({oct(mode)}): {signer_path}")

for sealed in [
    Path(os.environ.get("VAULT_DIR", "/var/lib/adpbetty-vault")) / "LEDGER.jsonl",
    Path(os.environ.get("VAULT_DIR", "/var/lib/adpbetty-vault")) / "LEDGER.sha256",
]:
    if sealed.exists():
        if sealed.is_symlink():
            failures.append(f"Symlink forbidden for sealed artifact: {sealed}")
        else:
            mode = stat.S_IMODE(sealed.stat().st_mode)
            if mode & 0o007:
                failures.append(f"World-accessible sealed artifact ({oct(mode)}): {sealed}")

if failures:
    for item in failures:
        print(f"FAIL: {item}", file=sys.stderr)
    sys.exit(1)

print("Permission checks passed.")
PY

inventory: check-tools
	ALLOWED_OWNERS="$(ALLOWED_OWNERS)" \
	SCAN_ROOT="$(PWD)" \
	OUT_JSON="$(INVENTORY_JSON)" \
	bash scripts/find_my_github_assets.sh

verify-bundle: check-tools
	@test -d "$(BUNDLE_DIR)" || { echo "Missing BUNDLE_DIR: $(BUNDLE_DIR)" >&2; exit 1; }
	@test -r "$(ALLOWED_SIGNERS)" || { echo "Unreadable ALLOWED_SIGNERS: $(ALLOWED_SIGNERS)" >&2; exit 1; }
	@test -s "$(ALLOWED_SIGNERS)" || { echo "Empty ALLOWED_SIGNERS: $(ALLOWED_SIGNERS)" >&2; exit 1; }
	@if [ -n "$(KRL_FILE)" ]; then \
		test -r "$(KRL_FILE)" && test -s "$(KRL_FILE)" || { echo "Invalid KRL_FILE: $(KRL_FILE)" >&2; exit 1; }; \
		SSH_ALLOWED_SIGNERS="$(ALLOWED_SIGNERS)" \
		SSH_KRL_FILE="$(KRL_FILE)" \
		EXPECTED_OWNER="$(EXPECTED_OWNER)" \
		bash scripts/verify_bundle.sh "$(BUNDLE_DIR)"; \
	else \
		SSH_ALLOWED_SIGNERS="$(ALLOWED_SIGNERS)" \
		EXPECTED_OWNER="$(EXPECTED_OWNER)" \
		bash scripts/verify_bundle.sh "$(BUNDLE_DIR)"; \
	fi

verify-all: check-tools schema-check perms-check test
bundle.sh0750# Permissions (apply only to owned repo/vault paths)
chmod 0750 scripts/*.sh
chmod 0640 artifacts/*.json 2>/dev/null || true
chmod 0440 /var/lib/adpbetty-vault/LEDGER.jsonl /var/lib/adpbetty-vault/LEDGER.sha256 2>/dev/null || true

# Offline test pass
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_preflight_tools.py \
  tests/test_workflow_ordering.py \
  tests/test_adpbetty.py
0750# Permissions (apply only to owned repo/vault paths)
chmod 0750 scripts/*.sh
chmod 0640 artifacts/*.json 2>/dev/null || true
chmod 0440 /var/lib/adpbetty-vault/LEDGER.jsonl /var/lib/adpbetty-vault/LEDGER.sha256 2>/dev/null || true

# Offline test pass
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_preflight_tools.py \
  tests/test_workflow_ordering.py \
  tests/test_adpbetty.py
0440[![License: MIT OR Apache-2.0](https://img.shields.io/badge/License-MIT%20OR%20Apache--2.0-blue.svg)](#licensing)
[![Offline First](https://img.shields.io/badge/Execution-Offline--First-brightgreen.svg)](#security-controls)
[![Fail Closed](https://img.shields.io/badge/Policy-Fail--Closed-critical.svg)](#security-controls)
0440PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
0440{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.invalid/schemas/truth_finder_audit.schema.json",
  "title": "Truth Finder Audit Report",
  "type": "object",
  "required": ["schema_version", "target_scope", "findings", "caught_in_the_act"],
  "additionalProperties": false,
  "properties": {
    "schema_version": { "type": "integer", "const": 1 },
    "target_scope": { "type": "string", "minLength": 1 },
    "findings": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["invariant_id", "path", "status"],
        "properties": {
          "invariant_id": { "type": "string" },
          "path": { "type": "string" },
          "status": { "type": "string", "enum": ["pass", "fail", "skip"] }
        }
      }
    },
    "caught_in_the_act": {
      "type": "array",
      "items": { "type": "object" }
    }
  }
}
SPDX-License-Identifier: MIT OR Apache-2.0
Copyright (c) 2026 Robert Edward Evans
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.invalid/schemas/provenance.schema.json",
  "title": "Vault Bundle Provenance",
  "type": "object",
  "required": [
    "schema_version",
    "owner",
    "repo",
    "signer_principal",
    "bundle_sha256",
    "allowed_owners"
  ],
  "additionalProperties": false,
  "properties": {
    "schema_version": { "type": "integer", "const": 1 },
    "owner": {
      "type": "string",
      "enum": ["re1Lucky365", "adpsnake7-beep", "adpbetty"]
    },
    "repo": { "type": "string", "minLength": 1 },
    "signer_principal": { "type": "string", "minLength": 1 },
    "bundle_sha256": {
      "type": "string",
      "pattern": "^[0-9a-f]{64}$"
    },
    "allowed_owners": {
      "type": "array",
      "minItems": 1,
      "items": { "type": "string", "minLength": 1 }
    }
  }
}
https://json-schema.org/draft/2020-12/schema#!/usr/bin/env bash
# SPDX-License-Identifier: MIT OR Apache-2.0
set -euo pipefail

: "${ALLOWED_OWNERS:=re1Lucky365,adpsnake7-beep,adpbetty}"
: "${SCAN_ROOT:=${PWD}}"
: "${OUT_JSON:=artifacts/github_assets_inventory.json}"

mkdir -p "$(dirname "${OUT_JSON}")"

python3 - "${SCAN_ROOT}" "${ALLOWED_OWNERS}" "${OUT_JSON}" <<'PY'
from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import subprocess
import sys

scan_root = Path(sys.argv[1]).resolve()
allowed_owners = [o.strip() for o in sys.argv[2].split(",") if o.strip()]
out_json = Path(sys.argv[3]).resolve()

repos: list[dict[str, object]] = []
for root, dirs, _files in os.walk(scan_root):
    root_path = Path(root)
    if (root_path / ".git").exists():
        dirs[:] = []
        remotes: dict[str, str] = {}
        try:
            proc = subprocess.run(
                ["git", "remote", "-v"],
                cwd=root_path,
                check=True,
                text=True,
                capture_output=True,
            )
            for line in proc.stdout.splitlines():
                parts = line.split()
                if len(parts) >= 2:
                    remotes[parts[0]] = parts[1]
        except subprocess.CalledProcessError:
            pass

        matched_owners = [
            owner for owner in allowed_owners
            if any(owner in url for url in remotes.values())
        ]
        head_sha = None
        try:
            head_sha = subprocess.run(
                ["git", "rev-parse", "HEAD"],
                cwd=root_path,
                check=True,
                text=True,
                capture_output=True,
            ).stdout.strip()
        except subprocess.CalledProcessError:
            pass

        repos.append({
            "path": str(root_path),
            "head": head_sha,
            "remotes": remotes,
            "matched_allowed_owners": matched_owners,
        })

payload = {
    "schema_version": 1,
    "scan_root": str(scan_root),
    "allowed_owners": allowed_owners,
    "repositories": sorted(repos, key=lambda r: str(r["path"])),
}
raw = (json.dumps(payload, indent=2, sort_keys=True) + "\n").encode("utf-8")
tmp = out_json.with_suffix(".tmp")
tmp.write_bytes(raw)
os.chmod(tmp, 0o640)
os.replace(tmp, out_json)
digest = hashlib.sha256(raw).hexdigest()
out_json.with_suffix(".json.sha256").write_text(f"{digest}  {out_json.name}\n", encoding="utf-8")
PY
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "schema_version": 1,
  "scope": "owned_repositories_and_vault_only",
  "vault_path": "/var/lib/adpbetty-vault",
  "allowed_owners": [
    "re1Lucky365",
    "adpsnake7-beep",
    "adpbetty"
  ],
  "defaults": {
    "dry_run": true,
    "push_mode": "safe",
    "offline_only": true,
    "reject_symlinks": true,
    "fail_closed": true
  },
  "permissions": {
    "sealed_bundles_and_sidecars": "0440",
    "keys_and_signers": "0600",
    "scripts": "0750"
  },
  "license": {
    "spdx": "MIT OR Apache-2.0"
  }
}
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
SCRIPT.is
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    empty_krl = tmp_path / "empty.krl"
    empty_krl.write_bytes(b"")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=empty_krl)
    assert proc.returncode != 0, "Expected empty SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "empty" in combined.lower() or "error" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    malformed_krl = tmp_path / "malformed.krl"
    malformed_krl.write_bytes(b"NOT-A-VALID-SSH-KRL-BINARY-HEADER\x00\xff\n")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=malformed_krl)
    assert proc.returncode != 0, "Expected malformed SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "error" in combined.lower() or "invalid" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    malformed_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=malformed_allowed,
    )
    malformed_allowed.write_text(
        "vault-signer not-a-valid-ssh-key-line\n",
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, malformed_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected malformed SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
        or "invalid" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_namespace(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )

    pub_line = pub.read_text(encoding="utf-8").strip()
    key_type, key_b64 = pub_line.split()[:2]
    mismatched_allowed.write_text(
        f'vault-signer namespaces="file" {key_type} {key_b64}\n',
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS namespace to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "namespace" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_corrupted_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    original = sig_path.read_text(encoding="utf-8")
    corrupted = original.replace("-----END SSH SIGNATURE-----", "CORRUPTED\n-----END SSH SIGNATURE-----")
    if corrupted == original:
        corrupted = original[:-16] + "CORRUPTED-SIG\n"
    sig_path.write_text(corrupted, encoding="utf-8")

    # Reseal MANIFEST.sha256 so the test isolates SSHSIG verification failure from manifest mismatch.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file, sig_path])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected corrupted SSHSIG signature to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "ssh-keygen" in combined.lower()
        or "signature" in combined.lower()
        or "sshsig" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_missing_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    sig_path.unlink()

    # Reseal MANIFEST.sha256 without the signature so verification isolates the missing .sig check.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected missing SSHSIG signature file to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        ".sig" in combined.lower()
        or "signature" in combined.lower()
        or "missing" in combined.lower()
        or "error" in combined.lower()
    )
def test_verify_bundle_rejects_missing_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    sig_path.unlink()

    # Reseal MANIFEST.sha256 without the signature so verification isolates the missing .sig check.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected missing SSHSIG signature file to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        ".sig" in combined.lower()
        or "signature" in combined.lower()
        or "missing" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
Add All missing master scripts and all master Jason scripts and keys badges and permissions and license fully legal and protected globally 
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
SCRIPT.is
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    empty_krl = tmp_path / "empty.krl"
    empty_krl.write_bytes(b"")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=empty_krl)
    assert proc.returncode != 0, "Expected empty SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "empty" in combined.lower() or "error" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    malformed_krl = tmp_path / "malformed.krl"
    malformed_krl.write_bytes(b"NOT-A-VALID-SSH-KRL-BINARY-HEADER\x00\xff\n")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=malformed_krl)
    assert proc.returncode != 0, "Expected malformed SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "error" in combined.lower() or "invalid" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    malformed_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=malformed_allowed,
    )
    malformed_allowed.write_text(
        "vault-signer not-a-valid-ssh-key-line\n",
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, malformed_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected malformed SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
        or "invalid" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_namespace(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )

    pub_line = pub.read_text(encoding="utf-8").strip()
    key_type, key_b64 = pub_line.split()[:2]
    mismatched_allowed.write_text(
        f'vault-signer namespaces="file" {key_type} {key_b64}\n',
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS namespace to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "namespace" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_corrupted_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    original = sig_path.read_text(encoding="utf-8")
    corrupted = original.replace("-----END SSH SIGNATURE-----", "CORRUPTED\n-----END SSH SIGNATURE-----")
    if corrupted == original:
        corrupted = original[:-16] + "CORRUPTED-SIG\n"
    sig_path.write_text(corrupted, encoding="utf-8")

    # Reseal MANIFEST.sha256 so the test isolates SSHSIG verification failure from manifest mismatch.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file, sig_path])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected corrupted SSHSIG signature to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "ssh-keygen" in combined.lower()
        or "signature" in combined.lower()
        or "sshsig" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_missing_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    sig_path.unlink()

    # Reseal MANIFEST.sha256 without the signature so verification isolates the missing .sig check.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected missing SSHSIG signature file to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        ".sig" in combined.lower()
        or "signature" in combined.lower()
        or "missing" in combined.lower()
        or "error" in combined.lower()
    )
def test_verify_bundle_rejects_missing_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    sig_path.unlink()

    # Reseal MANIFEST.sha256 without the signature so verification isolates the missing .sig check.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected missing SSHSIG signature file to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        ".sig" in combined.lower()
        or "signature" in combined.lower()
        or "missing" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
Add All missing master scripts and all master Jason scripts and keys badges and permissions and license fully legal and protected globally 
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
SCRIPT.is
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    empty_krl = tmp_path / "empty.krl"
    empty_krl.write_bytes(b"")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=empty_krl)
    assert proc.returncode != 0, "Expected empty SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "empty" in combined.lower() or "error" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    malformed_krl = tmp_path / "malformed.krl"
    malformed_krl.write_bytes(b"NOT-A-VALID-SSH-KRL-BINARY-HEADER\x00\xff\n")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=malformed_krl)
    assert proc.returncode != 0, "Expected malformed SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "error" in combined.lower() or "invalid" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    malformed_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=malformed_allowed,
    )
    malformed_allowed.write_text(
        "vault-signer not-a-valid-ssh-key-line\n",
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, malformed_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected malformed SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
        or "invalid" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_namespace(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )

    pub_line = pub.read_text(encoding="utf-8").strip()
    key_type, key_b64 = pub_line.split()[:2]
    mismatched_allowed.write_text(
        f'vault-signer namespaces="file" {key_type} {key_b64}\n',
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS namespace to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "namespace" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_corrupted_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    original = sig_path.read_text(encoding="utf-8")
    corrupted = original.replace("-----END SSH SIGNATURE-----", "CORRUPTED\n-----END SSH SIGNATURE-----")
    if corrupted == original:
        corrupted = original[:-16] + "CORRUPTED-SIG\n"
    sig_path.write_text(corrupted, encoding="utf-8")

    # Reseal MANIFEST.sha256 so the test isolates SSHSIG verification failure from manifest mismatch.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file, sig_path])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected corrupted SSHSIG signature to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "ssh-keygen" in combined.lower()
        or "signature" in combined.lower()
        or "sshsig" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_missing_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    sig_path.unlink()

    # Reseal MANIFEST.sha256 without the signature so verification isolates the missing .sig check.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected missing SSHSIG signature file to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        ".sig" in combined.lower()
        or "signature" in combined.lower()
        or "missing" in combined.lower()
        or "error" in combined.lower()
    )
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
SCRIPT.is
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    empty_krl = tmp_path / "empty.krl"
    empty_krl.write_bytes(b"")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=empty_krl)
    assert proc.returncode != 0, "Expected empty SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "empty" in combined.lower() or "error" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    malformed_krl = tmp_path / "malformed.krl"
    malformed_krl.write_bytes(b"NOT-A-VALID-SSH-KRL-BINARY-HEADER\x00\xff\n")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=malformed_krl)
    assert proc.returncode != 0, "Expected malformed SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "error" in combined.lower() or "invalid" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    malformed_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=malformed_allowed,
    )
    malformed_allowed.write_text(
        "vault-signer not-a-valid-ssh-key-line\n",
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, malformed_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected malformed SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
        or "invalid" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_namespace(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )

    pub_line = pub.read_text(encoding="utf-8").strip()
    key_type, key_b64 = pub_line.split()[:2]
    mismatched_allowed.write_text(
        f'vault-signer namespaces="file" {key_type} {key_b64}\n',
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS namespace to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "namespace" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_corrupted_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    original = sig_path.read_text(encoding="utf-8")
    corrupted = original.replace("-----END SSH SIGNATURE-----", "CORRUPTED\n-----END SSH SIGNATURE-----")
    if corrupted == original:
        corrupted = original[:-16] + "CORRUPTED-SIG\n"
    sig_path.write_text(corrupted, encoding="utf-8")

    # Reseal MANIFEST.sha256 so the test isolates SSHSIG verification failure from manifest mismatch.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file, sig_path])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected corrupted SSHSIG signature to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "ssh-keygen" in combined.lower()
        or "signature" in combined.lower()
        or "sshsig" in combined.lower()
        or "error" in combined.lower()
    )
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
SCRIPT.is
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    empty_krl = tmp_path / "empty.krl"
    empty_krl.write_bytes(b"")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=empty_krl)
    assert proc.returncode != 0, "Expected empty SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "empty" in combined.lower() or "error" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    malformed_krl = tmp_path / "malformed.krl"
    malformed_krl.write_bytes(b"NOT-A-VALID-SSH-KRL-BINARY-HEADER\x00\xff\n")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=malformed_krl)
    assert proc.returncode != 0, "Expected malformed SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "error" in combined.lower() or "invalid" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    malformed_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=malformed_allowed,
    )
    malformed_allowed.write_text(
        "vault-signer not-a-valid-ssh-key-line\n",
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, malformed_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected malformed SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
        or "invalid" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_namespace(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )

    pub_line = pub.read_text(encoding="utf-8").strip()
    key_type, key_b64 = pub_line.split()[:2]
    mismatched_allowed.write_text(
        f'vault-signer namespaces="file" {key_type} {key_b64}\n',
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS namespace to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "namespace" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
def test_verify_bundle_rejects_malformed_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    malformed_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=malformed_allowed,
    )
    malformed_allowed.write_text(
        "vault-signer not-a-valid-ssh-key-line\n",
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, malformed_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected malformed SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
        or "invalid" in combined.lower()
    )
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
def test_verify_bundle_rejects_malformed_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    malformed_krl = tmp_path / "malformed.krl"
    malformed_krl.write_bytes(b"NOT-A-VALID-SSH-KRL-BINARY-HEADER\x00\xff\n")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=malformed_krl)
    assert proc.returncode != 0, "Expected malformed SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "error" in combined.lower() or "invalid" in combined.lower()
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
SCRIPT.is
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    empty_krl = tmp_path / "empty.krl"
    empty_krl.write_bytes(b"")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=empty_krl)
    assert proc.returncode != 0, "Expected empty SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "empty" in combined.lower() or "error" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    malformed_krl = tmp_path / "malformed.krl"
    malformed_krl.write_bytes(b"NOT-A-VALID-SSH-KRL-BINARY-HEADER\x00\xff\n")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=malformed_krl)
    assert proc.returncode != 0, "Expected malformed SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "error" in combined.lower() or "invalid" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    empty_krl = tmp_path / "empty.krl"
    empty_krl.write_bytes(b"")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=empty_krl)
    assert proc.returncode != 0, "Expected empty SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "empty" in combined.lower() or "error" in combined.lower()
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
SCRIPT.is
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    empty_krl = tmp_path / "empty.krl"
    empty_krl.write_bytes(b"")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=empty_krl)
    assert proc.returncode != 0, "Expected empty SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "empty" in combined.lower() or "error" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    malformed_krl = tmp_path / "malformed.krl"
    malformed_krl.write_bytes(b"NOT-A-VALID-SSH-KRL-BINARY-HEADER\x00\xff\n")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=malformed_krl)
    assert proc.returncode != 0, "Expected malformed SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "error" in combined.lower() or "invalid" in combined.lower()
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
SCRIPT.is
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    empty_krl = tmp_path / "empty.krl"
    empty_krl.write_bytes(b"")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=empty_krl)
    assert proc.returncode != 0, "Expected empty SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "empty" in combined.lower() or "error" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    malformed_krl = tmp_path / "malformed.krl"
    malformed_krl.write_bytes(b"NOT-A-VALID-SSH-KRL-BINARY-HEADER\x00\xff\n")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=malformed_krl)
    assert proc.returncode != 0, "Expected malformed SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "error" in combined.lower() or "invalid" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
SCRIPT.is
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    empty_krl = tmp_path / "empty.krl"
    empty_krl.write_bytes(b"")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=empty_krl)
    assert proc.returncode != 0, "Expected empty SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "empty" in combined.lower() or "error" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    empty_krl = tmp_path / "empty.krl"
    empty_krl.write_bytes(b"")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=empty_krl)
    assert proc.returncode != 0, "Expected empty SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "empty" in combined.lower() or "error" in combined.lower()
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
SCRIPT.is
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)No software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
from __future__ import annotations

import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
BUNDLE_SCRIPT = REPO_ROOT / "scripts" / "bundle_and_mirror.sh"


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim so signing/verification never needs a keyring."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        'out=""\n'
        'sig=""\n'
        'data=""\n'
        'mode=""\n'
        "while [[ $# -gt 0 ]]; do\n"
        '  case "$1" in\n'
        '    --detach-sign) mode="sign"; shift ;;\n'
        '    --verify) mode="verify"; shift; sig="${1:-}"; data="${2:-}"; break ;;\n'
        '    --output) shift; out="${1:-}"; shift ;;\n'
        '    --batch|--yes|--armor|--no-tty) shift ;;\n'
        "    *) shift ;;\n"
        "  esac\n"
        "done\n"
        'if [[ "$mode" == "sign" ]]; then\n'
        '  [[ -n "$out" ]] || exit 1\n'
        '  printf "VALID-OFFLINE-GPG-SIG\\n" > "$out"\n'
        "  exit 0\n"
        "fi\n"
        'if [[ "$mode" == "verify" ]]; then\n'
        '  [[ -n "$sig" && -f "$sig" ]] || exit 1\n'
        '  [[ -n "$data" && -f "$data" ]] || exit 1\n'
        '  grep -q "^VALID-OFFLINE-GPG-SIG$" "$sig"\n'
        "  exit 0\n"
        "fi\n"
        "exit 1\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _init_repo_with_file(repo_dir: Path, rel_name: str, content: str) -> None:
    repo_dir.mkdir(parents=True, exist_ok=True)
    subprocess.run(["git", "init", "-b", "main"], cwd=repo_dir, check=True, capture_output=True)
    for key, val in (
        ("user.email", "test@example.invalid"),
        ("user.name", "Vault Test"),
        ("commit.gpgsign", "false"),
    ):
        subprocess.run(
            ["git", "config", key, val],
            cwd=repo_dir,
            check=True,
            capture_output=True,
        )
    target = repo_dir / rel_name
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(content, encoding="utf-8")
    subprocess.run(["git", "add", rel_name], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add fixture file"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )


def _run_bundle_script(
    source_repo: Path,
    out_root: Path,
    fake_bin: Path,
    scan_mode: str = "strict",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    env["SOURCE_REPO"] = str(source_repo)
    env["REPO_NAME"] = "adpbetty-one-way-vault"
    env["OUT_ROOT"] = str(out_root)
    env["SIGN_MODE"] = "gpg"
    env["SECRET_SCAN_MODE"] = scan_mode
    env["SECRET_SCAN_ENGINE"] = "builtin"
    env["REQUIRE_EXTERNAL_SCANNER"] = "0"
    env["DRY_RUN"] = "1"
    env["GIT_TERMINAL_PROMPT"] = "0"
    return subprocess.run(
        ["bash", str(BUNDLE_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


@pytest.mark.parametrize(
    ("case_name", "rel_path", "secret_payload"),
    [
        (
            "private-key-pem",
            "keys/id_rsa",
            "-----BEGIN OPENSSH PRIVATE KEY-----\nfake-key-material\n-----END OPENSSH PRIVATE KEY-----\n",
        ),
        (
            "github-pat",
            "config/token.txt",
            "ghp_1234567890abcdefghijklmnopqrstuvwx\n",
        ),
        (
            "aws-access-key",
            "config/aws.env",
            "AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n",
        ),
    ],
)
def test_bundle_script_blocks_export_on_tracked_secret(
    tmp_path: Path,
    case_name: str,
    rel_path: str,
    secret_payload: str,
):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / f"repo-{case_name}"
    out_root = tmp_path / f"exports-{case_name}"
    _init_repo_with_file(repo_dir, rel_path, secret_payload)

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode != 0, f"Expected export to fail for {case_name}"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Offline secret scan blocked bundle export" in combined
    created_dirs = list(out_root.iterdir()) if out_root.exists() else []
    assert created_dirs == [], f"Expected no bundle export dir on block, got: {created_dirs}"


def test_bundle_script_allows_clean_repo_export(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-clean"
    out_root = tmp_path / "exports-clean"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected clean export to pass, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    export_dir = created_dirs[0]
    assert (export_dir / "MANIFEST.sha256").is_file()
    if (export_dir / "PROVENANCE.json").exists():
        assert (export_dir / "PROVENANCE.json").stat().st_size > 0


def test_bundle_script_ignores_untracked_ignored_files(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-ignored"
    out_root = tmp_path / "exports-ignored"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    gitignore = repo_dir / ".gitignore"
    gitignore.write_text(".env.local\nsecrets/\n", encoding="utf-8")
    subprocess.run(["git", "add", ".gitignore"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add gitignore"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )

    (repo_dir / ".env.local").write_text("AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n", encoding="utf-8")
    ignored_key = repo_dir / "secrets" / "local_key.pem"
    ignored_key.parent.mkdir(parents=True, exist_ok=True)
    ignored_key.write_text(
        "-----BEGIN OPENSSH PRIVATE KEY-----\nlocal-only\n-----END OPENSSH PRIVATE KEY-----\n",
        encoding="utf-8",
    )

    check_ignore = subprocess.run(
        ["git", "check-ignore", "--quiet", ".env.local", "secrets/local_key.pem"],
        cwd=repo_dir,
        capture_output=True,
    )
    assert check_ignore.returncode == 0, "Expected fixture files to be git-ignored"

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected export to pass despite ignored files, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()
mirror.sh
# SPDX-License-Identifier: MIT OR Apache-2.0
"""Offline pytest coverage for scripts/verify_bundle.sh with real SSHSIG and KRL checks."""

from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"
ALLOWED_OWNERS = ("re1Lucky365", "adpsnake7-beep", "adpbetty")


def _sha256_file(path: Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()


def _write_manifest(bundle_dir: Path, files: list[Path]) -> Path:
    manifest = bundle_dir / "MANIFEST.sha256"
    lines = [f"{_sha256_file(p)}  {p.name}" for p in sorted(files, key=lambda item: item.name)]
    manifest.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest


def _generate_ed25519_keypair(key_dir: Path, name: str) -> tuple[Path, Path]:
    key_dir.mkdir(parents=True, exist_ok=True)
    priv = key_dir / name
    pub = Path(f"{priv}.pub")
    subprocess.run(
        ["ssh-keygen", "-t", "ed25519", "-N", "", "-C", f"{name}@local.invalid", "-f", str(priv)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert pub.is_file()
    return priv, pub


def _write_allowed_signers(path: Path, principal: str, pub_key_path: Path) -> None:
    pub_line = pub_key_path.read_text(encoding="utf-8").strip()
    parts = pub_line.split()
    key_type, key_b64 = parts[0], parts[1]
    path.write_text(f'{principal} namespaces="git" {key_type} {key_b64}\n', encoding="utf-8")


def _sign_sshsig(priv_key: Path, target: Path, namespace: str = "git") -> Path:
    subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "sign",
            "-f",
            str(priv_key),
            "-n",
            namespace,
            str(target),
        ],
        check=True,
        capture_output=True,
        text=True,
    )
    sig_path = Path(f"{target}.sig")
    assert sig_path.is_file(), f"Expected SSHSIG file at {sig_path}"
    return sig_path


def _build_krl_for_pubkey(krl_path: Path, pub_key_path: Path) -> None:
    subprocess.run(
        ["ssh-keygen", "-k", "-f", str(krl_path), str(pub_key_path)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert krl_path.is_file()


def _supports_krl_verify(allowed_signers: Path, krl_path: Path, sample_file: Path, sig_file: Path) -> bool:
    proc = subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "verify",
            "-f",
            str(allowed_signers),
            "-I",
            "vault-signer",
            "-n",
            "git",
            "-r",
            str(krl_path),
            "-s",
            str(sig_file),
        ],
        input=sample_file.read_bytes(),
        capture_output=True,
    )
    stderr = proc.stderr.decode("utf-8", errors="replace")
    if "unknown option -- r" in stderr or "invalid option -- 'r'" in stderr:
        return False
    return True


def _build_bundle_dir(
    tmp_path: Path,
    *,
    owner: str = "re1Lucky365",
    repo: str = "adpbetty-one-way-vault",
    signer_priv: Path,
    signer_pub: Path,
    allowed_signers: Path,
    principal: str = "vault-signer",
    tamper_manifest: bool = False,
    mismatch_provenance: bool = False,
) -> tuple[Path, Path]:
    bundle_dir = tmp_path / "bundle"
    bundle_dir.mkdir(parents=True, exist_ok=True)

    bundle_file = bundle_dir / f"{repo}.bundle"
    bundle_file.write_bytes(b"GITBUNDLE-TEST-PAYLOAD-v1\n")

    provenance = {
        "schema_version": 1,
        "owner": owner,
        "repo": repo,
        "signer_principal": principal,
        "bundle_sha256": _sha256_file(bundle_file),
        "allowed_owners": list(ALLOWED_OWNERS),
    }
    if mismatch_provenance:
        provenance["bundle_sha256"] = "0" * 64

    provenance_file = bundle_dir / "PROVENANCE.json"
    provenance_file.write_text(json.dumps(provenance, sort_keys=True) + "\n", encoding="utf-8")

    sig_file = _sign_sshsig(signer_priv, bundle_file, namespace="git")
    _write_allowed_signers(allowed_signers, principal, signer_pub)

    manifest = _write_manifest(bundle_dir, [bundle_file, provenance_file, sig_file])
    if tamper_manifest:
        manifest.write_text(
            f"{'f' * 64}  {bundle_file.name}\n",
            encoding="utf-8",
        )

    return bundle_dir, allowed_signers


def _run_verify_script(
    bundle_dir: Path,
    allowed_signers: Path,
    *,
    krl_path: Path | None = None,
    expected_owner: str = "re1Lucky365",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["BUNDLE_DIR"] = str(bundle_dir)
    env["SIGN_MODE"] = "sshsig"
    env["SSH_ALLOWED_SIGNERS"] = str(allowed_signers)
    env["SSH_SIGNER_PRINCIPAL"] = "vault-signer"
    env["ALLOWED_OWNERS"] = ",".join(ALLOWED_OWNERS)
    env["EXPECTED_OWNER"] = expected_owner
    env["OFFLINE_ONLY"] = "1"
    if krl_path is not None:
        env["SSH_KRL_FILE"] = str(krl_path)
    else:
        env.pop("SSH_KRL_FILE", None)

    return subprocess.run(
        ["bash", str(VERIFY_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


def test_verify_bundle_valid_sshsig_and_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="re1Lucky365",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode == 0, f"Expected valid bundle to pass:\n{proc.stdout}\n{proc.stderr}"


def test_verify_bundle_rejects_tampered_manifest(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        tamper_manifest=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_mismatched_provenance(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        mismatch_provenance=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_unallowlisted_owner(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="untrusted-org",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="untrusted-org")
    assert proc.returncode != 0


def test_verify_bundle_rejects_revoked_krl_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    krl_path = tmp_path / "revoked.krl"
    _build_krl_for_pubkey(krl_path, pub)

    sample = bundle_dir / "adpbetty-one-way-vault.bundle"
    sig = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    if not _supports_krl_verify(allowed, krl_path, sample, sig):
        pytest.skip("ssh-keygen in this environment does not support -Y verify -r KRL checks")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=krl_path)
    assert proc.returncode != 0, "Expected revoked KRL key to fail verification"


def test_verify_bundle_rejects_untrusted_signer_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    signer_priv, signer_pub = _generate_ed25519_keypair(tmp_path / "keys", "signer")
    _, other_pub = _generate_ed25519_keypair(tmp_path / "keys", "other")
    allowed = tmp_path / "allowed_signers"

    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=signer_priv,
        signer_pub=signer_pub,
        allowed_signers=allowed,
    )
    # Replace allowed_signers with a different key so signature verification must fail.
    _write_allowed_signers(allowed, "vault-signer", other_pub)

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0
2.
# SPDX-License-Identifier: MIT OR Apache-2.0
"""Offline pytest coverage for scripts/verify_bundle.sh with real SSHSIG and KRL checks."""

from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"
ALLOWED_OWNERS = ("re1Lucky365", "adpsnake7-beep", "adpbetty")


def _sha256_file(path: Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()


def _write_manifest(bundle_dir: Path, files: list[Path]) -> Path:
    manifest = bundle_dir / "MANIFEST.sha256"
    lines = [f"{_sha256_file(p)}  {p.name}" for p in sorted(files, key=lambda item: item.name)]
    manifest.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest


def _generate_ed25519_keypair(key_dir: Path, name: str) -> tuple[Path, Path]:
    key_dir.mkdir(parents=True, exist_ok=True)
    priv = key_dir / name
    pub = Path(f"{priv}.pub")
    subprocess.run(
        ["ssh-keygen", "-t", "ed25519", "-N", "", "-C", f"{name}@local.invalid", "-f", str(priv)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert pub.is_file()
    return priv, pub


def _write_allowed_signers(path: Path, principal: str, pub_key_path: Path) -> None:
    pub_line = pub_key_path.read_text(encoding="utf-8").strip()
    parts = pub_line.split()
    key_type, key_b64 = parts[0], parts[1]
    path.write_text(f'{principal} namespaces="git" {key_type} {key_b64}\n', encoding="utf-8")


def _sign_sshsig(priv_key: Path, target: Path, namespace: str = "git") -> Path:
    subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "sign",
            "-f",
            str(priv_key),
            "-n",
            namespace,
            str(target),
        ],
        check=True,
        capture_output=True,
        text=True,
    )
    sig_path = Path(f"{target}.sig")
    assert sig_path.is_file(), f"Expected SSHSIG file at {sig_path}"
    return sig_path


def _build_krl_for_pubkey(krl_path: Path, pub_key_path: Path) -> None:
    subprocess.run(
        ["ssh-keygen", "-k", "-f", str(krl_path), str(pub_key_path)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert krl_path.is_file()


def _supports_krl_verify(allowed_signers: Path, krl_path: Path, sample_file: Path, sig_file: Path) -> bool:
    proc = subprocess.run(
        [
            "ssh-keygenNo software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)def test_verify_bundle_rejects_unreadable_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    unreadable_krl = tmp_path / "unreadable.krl"
    _build_krl_for_pubkey(unreadable_krl, pub)
    os.chmod(unreadable_krl, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, allowed, krl_path=unreadable_krl)
    finally:
        os.chmod(unreadable_krl, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "unreadable" in combined.lower() or "error" in combined.lower()
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)proc.stdout1234567890from __future__ import annotations

import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
BUNDLE_SCRIPT = REPO_ROOT / "scripts" / "bundle_and_mirror.sh"


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim so signing/verification never needs a keyring."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        'out=""\n'
        'sig=""\n'
        'data=""\n'
        'mode=""\n'
        "while [[ $# -gt 0 ]]; do\n"
        '  case "$1" in\n'
        '    --detach-sign) mode="sign"; shift ;;\n'
        '    --verify) mode="verify"; shift; sig="${1:-}"; data="${2:-}"; break ;;\n'
        '    --output) shift; out="${1:-}"; shift ;;\n'
        '    --batch|--yes|--armor|--no-tty) shift ;;\n'
        "    *) shift ;;\n"
        "  esac\n"
        "done\n"
        'if [[ "$mode" == "sign" ]]; then\n'
        '  [[ -n "$out" ]] || exit 1\n'
        '  printf "VALID-OFFLINE-GPG-SIG\\n" > "$out"\n'
        "  exit 0\n"
        "fi\n"
        'if [[ "$mode" == "verify" ]]; then\n'
        '  [[ -n "$sig" && -f "$sig" ]] || exit 1\n'
        '  [[ -n "$data" && -f "$data" ]] || exit 1\n'
        '  grep -q "^VALID-OFFLINE-GPG-SIG$" "$sig"\n'
        "  exit 0\n"
        "fi\n"
        "exit 1\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _init_repo_with_file(repo_dir: Path, rel_name: str, content: str) -> None:
    repo_dir.mkdir(parents=True, exist_ok=True)
    subprocess.run(["git", "init", "-b", "main"], cwd=repo_dir, check=True, capture_output=True)
    for key, val in (
        ("user.email", "test@example.invalid"),
        ("user.name", "Vault Test"),
        ("commit.gpgsign", "false"),
    ):
        subprocess.run(
            ["git", "config", key, val],
            cwd=repo_dir,
            check=True,
            capture_output=True,
        )
    target = repo_dir / rel_name
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(content, encoding="utf-8")
    subprocess.run(["git", "add", rel_name], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add fixture file"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )


def _run_bundle_script(
    source_repo: Path,
    out_root: Path,
    fake_bin: Path,
    scan_mode: str = "strict",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    env["SOURCE_REPO"] = str(source_repo)
    env["REPO_NAME"] = "adpbetty-one-way-vault"
    env["OUT_ROOT"] = str(out_root)
    env["SIGN_MODE"] = "gpg"
    env["SECRET_SCAN_MODE"] = scan_mode
    env["SECRET_SCAN_ENGINE"] = "builtin"
    env["REQUIRE_EXTERNAL_SCANNER"] = "0"
    env["DRY_RUN"] = "1"
    env["GIT_TERMINAL_PROMPT"] = "0"
    return subprocess.run(
        ["bash", str(BUNDLE_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


@pytest.mark.parametrize(
    ("case_name", "rel_path", "secret_payload"),
    [
        (
            "private-key-pem",
            "keys/id_rsa",
            "-----BEGIN OPENSSH PRIVATE KEY-----\nfake-key-material\n-----END OPENSSH PRIVATE KEY-----\n",
        ),
        (
            "github-pat",
            "config/token.txt",
            "ghp_1234567890abcdefghijklmnopqrstuvwx\n",
        ),
        (
            "aws-access-key",
            "config/aws.env",
            "AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n",
        ),
    ],
)
def test_bundle_script_blocks_export_on_tracked_secret(
    tmp_path: Path,
    case_name: str,
    rel_path: str,
    secret_payload: str,
):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / f"repo-{case_name}"
    out_root = tmp_path / f"exports-{case_name}"
    _init_repo_with_file(repo_dir, rel_path, secret_payload)

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode != 0, f"Expected export to fail for {case_name}"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Offline secret scan blocked bundle export" in combined
    created_dirs = list(out_root.iterdir()) if out_root.exists() else []
    assert created_dirs == [], f"Expected no bundle export dir on block, got: {created_dirs}"


def test_bundle_script_allows_clean_repo_export(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-clean"
    out_root = tmp_path / "exports-clean"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected clean export to pass, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    export_dir = created_dirs[0]
    assert (export_dir / "MANIFEST.sha256").is_file()
    if (export_dir / "PROVENANCE.json").exists():
        assert (export_dir / "PROVENANCE.json").stat().st_size > 0


def test_bundle_script_ignores_untracked_ignored_files(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-ignored"
    out_root = tmp_path / "exports-ignored"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    gitignore = repo_dir / ".gitignore"
    gitignore.write_text(".env.local\nsecrets/\n", encoding="utf-8")
    subprocess.run(["git", "add", ".gitignore"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add gitignore"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )

    (repo_dir / ".env.local").write_text("AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n", encoding="utf-8")
    ignored_key = repo_dir / "secrets" / "local_key.pem"
    ignored_key.parent.mkdir(parents=True, exist_ok=True)
    ignored_key.write_text(
        "-----BEGIN OPENSSH PRIVATE KEY-----\nlocal-only\n-----END OPENSSH PRIVATE KEY-----\n",
        encoding="utf-8",
    )

    check_ignore = subprocess.run(
        ["git", "check-ignore", "--quiet", ".env.local", "secrets/local_key.pem"],
        cwd=repo_dir,
        capture_output=True,
    )
    assert check_ignore.returncode == 0, "Expected fixture files to be git-ignored"

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected export to pass despite ignored files, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()
mirror.sh
# SPDX-License-Identifier: MIT OR Apache-2.0
"""Offline pytest coverage for scripts/verify_bundle.sh with real SSHSIG and KRL checks."""

from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"
ALLOWED_OWNERS = ("re1Lucky365", "adpsnake7-beep", "adpbetty")


def _sha256_file(path: Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()


def _write_manifest(bundle_dir: Path, files: list[Path]) -> Path:
    manifest = bundle_dir / "MANIFEST.sha256"
    lines = [f"{_sha256_file(p)}  {p.name}" for p in sorted(files, key=lambda item: item.name)]
    manifest.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest


def _generate_ed25519_keypair(key_dir: Path, name: str) -> tuple[Path, Path]:
    key_dir.mkdir(parents=True, exist_ok=True)
    priv = key_dir / name
    pub = Path(f"{priv}.pub")
    subprocess.run(
        ["ssh-keygen", "-t", "ed25519", "-N", "", "-C", f"{name}@local.invalid", "-f", str(priv)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert pub.is_file()
    return priv, pub


def _write_allowed_signers(path: Path, principal: str, pub_key_path: Path) -> None:
    pub_line = pub_key_path.read_text(encoding="utf-8").strip()
    parts = pub_line.split()
    key_type, key_b64 = parts[0], parts[1]
    path.write_text(f'{principal} namespaces="git" {key_type} {key_b64}\n', encoding="utf-8")


def _sign_sshsig(priv_key: Path, target: Path, namespace: str = "git") -> Path:
    subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "sign",
            "-f",
            str(priv_key),
            "-n",
            namespace,
            str(target),
        ],
        check=True,
        capture_output=True,
        text=True,
    )
    sig_path = Path(f"{target}.sig")
    assert sig_path.is_file(), f"Expected SSHSIG file at {sig_path}"
    return sig_path


def _build_krl_for_pubkey(krl_path: Path, pub_key_path: Path) -> None:
    subprocess.run(
        ["ssh-keygen", "-k", "-f", str(krl_path), str(pub_key_path)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert krl_path.is_file()


def _supports_krl_verify(allowed_signers: Path, krl_path: Path, sample_file: Path, sig_file: Path) -> bool:
    proc = subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "verify",
            "-f",
            str(allowed_signers),
            "-I",
            "vault-signer",
            "-n",
            "git",
            "-r",
            str(krl_path),
            "-s",
            str(sig_file),
        ],
        input=sample_file.read_bytes(),
        capture_output=True,
    )
    stderr = proc.stderr.decode("utf-8", errors="replace")
    if "unknown option -- r" in stderr or "invalid option -- 'r'" in stderr:
        return False
    return True


def _build_bundle_dir(
    tmp_path: Path,
    *,
    owner: str = "re1Lucky365",
    repo: str = "adpbetty-one-way-vault",
    signer_priv: Path,
    signer_pub: Path,
    allowed_signers: Path,
    principal: str = "vault-signer",
    tamper_manifest: bool = False,
    mismatch_provenance: bool = False,
) -> tuple[Path, Path]:
    bundle_dir = tmp_path / "bundle"
    bundle_dir.mkdir(parents=True, exist_ok=True)

    bundle_file = bundle_dir / f"{repo}.bundle"
    bundle_file.write_bytes(b"GITBUNDLE-TEST-PAYLOAD-v1\n")

    provenance = {
        "schema_version": 1,
        "owner": owner,
        "repo": repo,
        "signer_principal": principal,
        "bundle_sha256": _sha256_file(bundle_file),
        "allowed_owners": list(ALLOWED_OWNERS),
    }
    if mismatch_provenance:
        provenance["bundle_sha256"] = "0" * 64

    provenance_file = bundle_dir / "PROVENANCE.json"
    provenance_file.write_text(json.dumps(provenance, sort_keys=True) + "\n", encoding="utf-8")

    sig_file = _sign_sshsig(signer_priv, bundle_file, namespace="git")
    _write_allowed_signers(allowed_signers, principal, signer_pub)

    manifest = _write_manifest(bundle_dir, [bundle_file, provenance_file, sig_file])
    if tamper_manifest:
        manifest.write_text(
            f"{'f' * 64}  {bundle_file.name}\n",
            encoding="utf-8",
        )

    return bundle_dir, allowed_signers


def _run_verify_script(
    bundle_dir: Path,
    allowed_signers: Path,
    *,
    krl_path: Path | None = None,
    expected_owner: str = "re1Lucky365",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["BUNDLE_DIR"] = str(bundle_dir)
    env["SIGN_MODE"] = "sshsig"
    env["SSH_ALLOWED_SIGNERS"] = str(allowed_signers)
    env["SSH_SIGNER_PRINCIPAL"] = "vault-signer"
    env["ALLOWED_OWNERS"] = ",".join(ALLOWED_OWNERS)
    env["EXPECTED_OWNER"] = expected_owner
    env["OFFLINE_ONLY"] = "1"
    if krl_path is not None:
        env["SSH_KRL_FILE"] = str(krl_path)
    else:
        env.pop("SSH_KRL_FILE", None)

    return subprocess.run(
        ["bash", str(VERIFY_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


def test_verify_bundle_valid_sshsig_and_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="re1Lucky365",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode == 0, f"Expected valid bundle to pass:\n{proc.stdout}\n{proc.stderr}"


def test_verify_bundle_rejects_tampered_manifest(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        tamper_manifest=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_mismatched_provenance(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        mismatch_provenance=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_unallowlisted_owner(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="untrusted-org",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="untrusted-org")
    assert proc.returncode != 0


def test_verify_bundle_rejects_revoked_krl_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    krl_path = tmp_path / "revoked.krl"
    _build_krl_for_pubkey(krl_path, pub)

    sample = bundle_dir / "adpbetty-one-way-vault.bundle"
    sig = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    if not _supports_krl_verify(allowed, krl_path, sample, sig):
        pytest.skip("ssh-keygen in this environment does not support -Y verify -r KRL checks")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=krl_path)
    assert proc.returncode != 0, "Expected revoked KRL key to fail verification"


def test_verify_bundle_rejects_untrusted_signer_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    signer_priv, signer_pub = _generate_ed25519_keypair(tmp_path / "keys", "signer")
    _, other_pub = _generate_ed25519_keypair(tmp_path / "keys", "other")
    allowed = tmp_path / "allowed_signers"

    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=signer_priv,
        signer_pub=signer_pub,
        allowed_signers=allowed,
    )
    # Replace allowed_signers with a different key so signature verification must fail.
    _write_allowed_signers(allowed, "vault-signer", other_pub)

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0
2.
# SPDX-License-Identifier: MIT OR Apache-2.0
"""Offline pytest coverage for scripts/verify_bundle.sh with real SSHSIG and KRL checks."""

from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"
ALLOWED_OWNERS = ("re1Lucky365", "adpsnake7-beep", "adpbetty")


def _sha256_file(path: Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()


def _write_manifest(bundle_dir: Path, files: list[Path]) -> Path:
    manifest = bundle_dir / "MANIFEST.sha256"
    lines = [f"{_sha256_file(p)}  {p.name}" for p in sorted(files, key=lambda item: item.name)]
    manifest.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest


def _generate_ed25519_keypair(key_dir: Path, name: str) -> tuple[Path, Path]:
    key_dir.mkdir(parents=True, exist_ok=True)
    priv = key_dir / name
    pub = Path(f"{priv}.pub")
    subprocess.run(
        ["ssh-keygen", "-t", "ed25519", "-N", "", "-C", f"{name}@local.invalid", "-f", str(priv)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert pub.is_file()
    return priv, pub


def _write_allowed_signers(path: Path, principal: str, pub_key_path: Path) -> None:
    pub_line = pub_key_path.read_text(encoding="utf-8").strip()
    parts = pub_line.split()
    key_type, key_b64 = parts[0], parts[1]
    path.write_text(f'{principal} namespaces="git" {key_type} {key_b64}\n', encoding="utf-8")


def _sign_sshsig(priv_key: Path, target: Path, namespace: str = "git") -> Path:
    subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "sign",
            "-f",
            str(priv_key),
            "-n",
            namespace,
            str(target),
        ],
        check=True,
        capture_output=True,
        text=True,
    )
    sig_path = Path(f"{target}.sig")
    assert sig_path.is_file(), f"Expected SSHSIG file at {sig_path}"
    return sig_path


def _build_krl_for_pubkey(krl_path: Path, pub_key_path: Path) -> None:
    subprocess.run(
        ["ssh-keygen", "-k", "-f", str(krl_path), str(pub_key_path)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert krl_path.is_file()


def _supports_krl_verify(allowed_signers: Path, krl_path: Path, sample_file: Path, sig_file: Path) -> bool:
    proc = subprocess.run(
        [
            "ssh-keygen1234567890from __future__ import annotations

import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
BUNDLE_SCRIPT = REPO_ROOT / "scripts" / "bundle_and_mirror.sh"


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim so signing/verification never needs a keyring."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        'out=""\n'
        'sig=""\n'
        'data=""\n'
        'mode=""\n'
        "while [[ $# -gt 0 ]]; do\n"
        '  case "$1" in\n'
        '    --detach-sign) mode="sign"; shift ;;\n'
        '    --verify) mode="verify"; shift; sig="${1:-}"; data="${2:-}"; break ;;\n'
        '    --output) shift; out="${1:-}"; shift ;;\n'
        '    --batch|--yes|--armor|--no-tty) shift ;;\n'
        "    *) shift ;;\n"
        "  esac\n"
        "done\n"
        'if [[ "$mode" == "sign" ]]; then\n'
        '  [[ -n "$out" ]] || exit 1\n'
        '  printf "VALID-OFFLINE-GPG-SIG\\n" > "$out"\n'
        "  exit 0\n"
        "fi\n"
        'if [[ "$mode" == "verify" ]]; then\n'
        '  [[ -n "$sig" && -f "$sig" ]] || exit 1\n'
        '  [[ -n "$data" && -f "$data" ]] || exit 1\n'
        '  grep -q "^VALID-OFFLINE-GPG-SIG$" "$sig"\n'
        "  exit 0\n"
        "fi\n"
        "exit 1\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _init_repo_with_file(repo_dir: Path, rel_name: str, content: str) -> None:
    repo_dir.mkdir(parents=True, exist_ok=True)
    subprocess.run(["git", "init", "-b", "main"], cwd=repo_dir, check=True, capture_output=True)
    for key, val in (
        ("user.email", "test@example.invalid"),
        ("user.name", "Vault Test"),
        ("commit.gpgsign", "false"),
    ):
        subprocess.run(
            ["git", "config", key, val],
            cwd=repo_dir,
            check=True,
            capture_output=True,
        )
    target = repo_dir / rel_name
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(content, encoding="utf-8")
    subprocess.run(["git", "add", rel_name], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add fixture file"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )


def _run_bundle_script(
    source_repo: Path,
    out_root: Path,
    fake_bin: Path,
    scan_mode: str = "strict",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    env["SOURCE_REPO"] = str(source_repo)
    env["REPO_NAME"] = "adpbetty-one-way-vault"
    env["OUT_ROOT"] = str(out_root)
    env["SIGN_MODE"] = "gpg"
    env["SECRET_SCAN_MODE"] = scan_mode
    env["SECRET_SCAN_ENGINE"] = "builtin"
    env["REQUIRE_EXTERNAL_SCANNER"] = "0"
    env["DRY_RUN"] = "1"
    env["GIT_TERMINAL_PROMPT"] = "0"
    return subprocess.run(
        ["bash", str(BUNDLE_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


@pytest.mark.parametrize(
    ("case_name", "rel_path", "secret_payload"),
    [
        (
            "private-key-pem",
            "keys/id_rsa",
            "-----BEGIN OPENSSH PRIVATE KEY-----\nfake-key-material\n-----END OPENSSH PRIVATE KEY-----\n",
        ),
        (
            "github-pat",
            "config/token.txt",
            "ghp_1234567890abcdefghijklmnopqrstuvwx\n",
        ),
        (
            "aws-access-key",
            "config/aws.env",
            "AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n",
        ),
    ],
)
def test_bundle_script_blocks_export_on_tracked_secret(
    tmp_path: Path,
    case_name: str,
    rel_path: str,
    secret_payload: str,
):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / f"repo-{case_name}"
    out_root = tmp_path / f"exports-{case_name}"
    _init_repo_with_file(repo_dir, rel_path, secret_payload)

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode != 0, f"Expected export to fail for {case_name}"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Offline secret scan blocked bundle export" in combined
    created_dirs = list(out_root.iterdir()) if out_root.exists() else []
    assert created_dirs == [], f"Expected no bundle export dir on block, got: {created_dirs}"


def test_bundle_script_allows_clean_repo_export(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-clean"
    out_root = tmp_path / "exports-clean"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected clean export to pass, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    export_dir = created_dirs[0]
    assert (export_dir / "MANIFEST.sha256").is_file()
    if (export_dir / "PROVENANCE.json").exists():
        assert (export_dir / "PROVENANCE.json").stat().st_size > 0


def test_bundle_script_ignores_untracked_ignored_files(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-ignored"
    out_root = tmp_path / "exports-ignored"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    gitignore = repo_dir / ".gitignore"
    gitignore.write_text(".env.local\nsecrets/\n", encoding="utf-8")
    subprocess.run(["git", "add", ".gitignore"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add gitignore"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )

    (repo_dir / ".env.local").write_text("AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n", encoding="utf-8")
    ignored_key = repo_dir / "secrets" / "local_key.pem"
    ignored_key.parent.mkdir(parents=True, exist_ok=True)
    ignored_key.write_text(
        "-----BEGIN OPENSSH PRIVATE KEY-----\nlocal-only\n-----END OPENSSH PRIVATE KEY-----\n",
        encoding="utf-8",
    )

    check_ignore = subprocess.run(
        ["git", "check-ignore", "--quiet", ".env.local", "secrets/local_key.pem"],
        cwd=repo_dir,
        capture_output=True,
    )
    assert check_ignore.returncode == 0, "Expected fixture files to be git-ignored"

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected export to pass despite ignored files, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()
mirror.sh
# SPDX-License-Identifier: MIT OR Apache-2.0
"""Offline pytest coverage for scripts/verify_bundle.sh with real SSHSIG and KRL checks."""

from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"
ALLOWED_OWNERS = ("re1Lucky365", "adpsnake7-beep", "adpbetty")


def _sha256_file(path: Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()


def _write_manifest(bundle_dir: Path, files: list[Path]) -> Path:
    manifest = bundle_dir / "MANIFEST.sha256"
    lines = [f"{_sha256_file(p)}  {p.name}" for p in sorted(files, key=lambda item: item.name)]
    manifest.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest


def _generate_ed25519_keypair(key_dir: Path, name: str) -> tuple[Path, Path]:
    key_dir.mkdir(parents=True, exist_ok=True)
    priv = key_dir / name
    pub = Path(f"{priv}.pub")
    subprocess.run(
        ["ssh-keygen", "-t", "ed25519", "-N", "", "-C", f"{name}@local.invalid", "-f", str(priv)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert pub.is_file()
    return priv, pub


def _write_allowed_signers(path: Path, principal: str, pub_key_path: Path) -> None:
    pub_line = pub_key_path.read_text(encoding="utf-8").strip()
    parts = pub_line.split()
    key_type, key_b64 = parts[0], parts[1]
    path.write_text(f'{principal} namespaces="git" {key_type} {key_b64}\n', encoding="utf-8")


def _sign_sshsig(priv_key: Path, target: Path, namespace: str = "git") -> Path:
    subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "sign",
            "-f",
            str(priv_key),
            "-n",
            namespace,
            str(target),
        ],
        check=True,
        capture_output=True,
        text=True,
    )
    sig_path = Path(f"{target}.sig")
    assert sig_path.is_file(), f"Expected SSHSIG file at {sig_path}"
    return sig_path


def _build_krl_for_pubkey(krl_path: Path, pub_key_path: Path) -> None:
    subprocess.run(
        ["ssh-keygen", "-k", "-f", str(krl_path), str(pub_key_path)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert krl_path.is_file()


def _supports_krl_verify(allowed_signers: Path, krl_path: Path, sample_file: Path, sig_file: Path) -> bool:
    proc = subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "verify",
            "-f",
            str(allowed_signers),
            "-I",
            "vault-signer",
            "-n",
            "git",
            "-r",
            str(krl_path),
            "-s",
            str(sig_file),
        ],
        input=sample_file.read_bytes(),
        capture_output=True,
    )
    stderr = proc.stderr.decode("utf-8", errors="replace")
    if "unknown option -- r" in stderr or "invalid option -- 'r'" in stderr:
        return False
    return True


def _build_bundle_dir(
    tmp_path: Path,
    *,
    owner: str = "re1Lucky365",
    repo: str = "adpbetty-one-way-vault",
    signer_priv: Path,
    signer_pub: Path,
    allowed_signers: Path,
    principal: str = "vault-signer",
    tamper_manifest: bool = False,
    mismatch_provenance: bool = False,
) -> tuple[Path, Path]:
    bundle_dir = tmp_path / "bundle"
    bundle_dir.mkdir(parents=True, exist_ok=True)

    bundle_file = bundle_dir / f"{repo}.bundle"
    bundle_file.write_bytes(b"GITBUNDLE-TEST-PAYLOAD-v1\n")

    provenance = {
        "schema_version": 1,
        "owner": owner,
        "repo": repo,
        "signer_principal": principal,
        "bundle_sha256": _sha256_file(bundle_file),
        "allowed_owners": list(ALLOWED_OWNERS),
    }
    if mismatch_provenance:
        provenance["bundle_sha256"] = "0" * 64

    provenance_file = bundle_dir / "PROVENANCE.json"
    provenance_file.write_text(json.dumps(provenance, sort_keys=True) + "\n", encoding="utf-8")

    sig_file = _sign_sshsig(signer_priv, bundle_file, namespace="git")
    _write_allowed_signers(allowed_signers, principal, signer_pub)

    manifest = _write_manifest(bundle_dir, [bundle_file, provenance_file, sig_file])
    if tamper_manifest:
        manifest.write_text(
            f"{'f' * 64}  {bundle_file.name}\n",
            encoding="utf-8",
        )

    return bundle_dir, allowed_signers


def _run_verify_script(
    bundle_dir: Path,
    allowed_signers: Path,
    *,
    krl_path: Path | None = None,
    expected_owner: str = "re1Lucky365",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["BUNDLE_DIR"] = str(bundle_dir)
    env["SIGN_MODE"] = "sshsig"
    env["SSH_ALLOWED_SIGNERS"] = str(allowed_signers)
    env["SSH_SIGNER_PRINCIPAL"] = "vault-signer"
    env["ALLOWED_OWNERS"] = ",".join(ALLOWED_OWNERS)
    env["EXPECTED_OWNER"] = expected_owner
    env["OFFLINE_ONLY"] = "1"
    if krl_path is not None:
        env["SSH_KRL_FILE"] = str(krl_path)
    else:
        env.pop("SSH_KRL_FILE", None)

    return subprocess.run(
        ["bash", str(VERIFY_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


def test_verify_bundle_valid_sshsig_and_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="re1Lucky365",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode == 0, f"Expected valid bundle to pass:\n{proc.stdout}\n{proc.stderr}"


def test_verify_bundle_rejects_tampered_manifest(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        tamper_manifest=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_mismatched_provenance(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        mismatch_provenance=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_unallowlisted_owner(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="untrusted-org",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="untrusted-org")
    assert proc.returncode != 0


def test_verify_bundle_rejects_revoked_krl_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    krl_path = tmp_path / "revoked.krl"
    _build_krl_for_pubkey(krl_path, pub)

    sample = bundle_dir / "adpbetty-one-way-vault.bundle"
    sig = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    if not _supports_krl_verify(allowed, krl_path, sample, sig):
        pytest.skip("ssh-keygen in this environment does not support -Y verify -r KRL checks")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=krl_path)
    assert proc.returncode != 0, "Expected revoked KRL key to fail verification"


def test_verify_bundle_rejects_untrusted_signer_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    signer_priv, signer_pub = _generate_ed25519_keypair(tmp_path / "keys", "signer")
    _, other_pub = _generate_ed25519_keypair(tmp_path / "keys", "other")
    allowed = tmp_path / "allowed_signers"

    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=signer_priv,
        signer_pub=signer_pub,
        allowed_signers=allowed,
    )
    # Replace allowed_signers with a different key so signature verification must fail.
    _write_allowed_signers(allowed, "vault-signer", other_pub)

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0
2.
# SPDX-License-Identifier: MIT OR Apache-2.0
"""Offline pytest coverage for scripts/verify_bundle.sh with real SSHSIG and KRL checks."""

from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"
ALLOWED_OWNERS = ("re1Lucky365", "adpsnake7-beep", "adpbetty")


def _sha256_file(path: Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()


def _write_manifest(bundle_dir: Path, files: list[Path]) -> Path:
    manifest = bundle_dir / "MANIFEST.sha256"
    lines = [f"{_sha256_file(p)}  {p.name}" for p in sorted(files, key=lambda item: item.name)]
    manifest.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest


def _generate_ed25519_keypair(key_dir: Path, name: str) -> tuple[Path, Path]:
    key_dir.mkdir(parents=True, exist_ok=True)
    priv = key_dir / name
    pub = Path(f"{priv}.pub")
    subprocess.run(
        ["ssh-keygen", "-t", "ed25519", "-N", "", "-C", f"{name}@local.invalid", "-f", str(priv)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert pub.is_file()
    return priv, pub


def _write_allowed_signers(path: Path, principal: str, pub_key_path: Path) -> None:
    pub_line = pub_key_path.read_text(encoding="utf-8").strip()
    parts = pub_line.split()
    key_type, key_b64 = parts[0], parts[1]
    path.write_text(f'{principal} namespaces="git" {key_type} {key_b64}\n', encoding="utf-8")


def _sign_sshsig(priv_key: Path, target: Path, namespace: str = "git") -> Path:
    subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "sign",
            "-f",
            str(priv_key),
            "-n",
            namespace,
            str(target),
        ],
        check=True,
        capture_output=True,
        text=True,
    )
    sig_path = Path(f"{target}.sig")
    assert sig_path.is_file(), f"Expected SSHSIG file at {sig_path}"
    return sig_path


def _build_krl_for_pubkey(krl_path: Path, pub_key_path: Path) -> None:
    subprocess.run(
        ["ssh-keygen", "-k", "-f", str(krl_path), str(pub_key_path)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert krl_path.is_file()


def _supports_krl_verify(allowed_signers: Path, krl_path: Path, sample_file: Path, sig_file: Path) -> bool:
    proc = subprocess.run(
        [
            "ssh-keygen0proc.stdoutcheck_ignore.returncodeproc.stdout0check_ignore.returncode64PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_bundle_secret_scan.py tests/test_verify_bundle.py tests/test_master_pipeline.py
64# SPDX-License-Identifier: MIT OR Apache-2.0
"""Offline pytest coverage for scripts/verify_bundle.sh with real SSHSIG and KRL checks."""

from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"
ALLOWED_OWNERS = ("re1Lucky365", "adpsnake7-beep", "adpbetty")


def _sha256_file(path: Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()


def _write_manifest(bundle_dir: Path, files: list[Path]) -> Path:
    manifest = bundle_dir / "MANIFEST.sha256"
    lines = [f"{_sha256_file(p)}  {p.name}" for p in sorted(files, key=lambda item: item.name)]
    manifest.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest


def _generate_ed25519_keypair(key_dir: Path, name: str) -> tuple[Path, Path]:
    key_dir.mkdir(parents=True, exist_ok=True)
    priv = key_dir / name
    pub = Path(f"{priv}.pub")
    subprocess.run(
        ["ssh-keygen", "-t", "ed25519", "-N", "", "-C", f"{name}@local.invalid", "-f", str(priv)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert pub.is_file()
    return priv, pub


def _write_allowed_signers(path: Path, principal: str, pub_key_path: Path) -> None:
    pub_line = pub_key_path.read_text(encoding="utf-8").strip()
    parts = pub_line.split()
    key_type, key_b64 = parts[0], parts[1]
    path.write_text(f'{principal} namespaces="git" {key_type} {key_b64}\n', encoding="utf-8")


def _sign_sshsig(priv_key: Path, target: Path, namespace: str = "git") -> Path:
    subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "sign",
            "-f",
            str(priv_key),
            "-n",
            namespace,
            str(target),
        ],
        check=True,
        capture_output=True,
        text=True,
    )
    sig_path = Path(f"{target}.sig")
    assert sig_path.is_file(), f"Expected SSHSIG file at {sig_path}"
    return sig_path


def _build_krl_for_pubkey(krl_path: Path, pub_key_path: Path) -> None:
    subprocess.run(
        ["ssh-keygen", "-k", "-f", str(krl_path), str(pub_key_path)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert krl_path.is_file()


def _supports_krl_verify(allowed_signers: Path, krl_path: Path, sample_file: Path, sig_file: Path) -> bool:
    proc = subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "verify",
            "-f",
            str(allowed_signers),
            "-I",
            "vault-signer",
            "-n",
            "git",
            "-r",
            str(krl_path),
            "-s",
            str(sig_file),
        ],
        input=sample_file.read_bytes(),
        capture_output=True,
    )
    stderr = proc.stderr.decode("utf-8", errors="replace")
    if "unknown option -- r" in stderr or "invalid option -- 'r'" in stderr:
        return False
    return True


def _build_bundle_dir(
    tmp_path: Path,
    *,
    owner: str = "re1Lucky365",
    repo: str = "adpbetty-one-way-vault",
    signer_priv: Path,
    signer_pub: Path,
    allowed_signers: Path,
    principal: str = "vault-signer",
    tamper_manifest: bool = False,
    mismatch_provenance: bool = False,
) -> tuple[Path, Path]:
    bundle_dir = tmp_path / "bundle"
    bundle_dir.mkdir(parents=True, exist_ok=True)

    bundle_file = bundle_dir / f"{repo}.bundle"
    bundle_file.write_bytes(b"GITBUNDLE-TEST-PAYLOAD-v1\n")

    provenance = {
        "schema_version": 1,
        "owner": owner,
        "repo": repo,
        "signer_principal": principal,
        "bundle_sha256": _sha256_file(bundle_file),
        "allowed_owners": list(ALLOWED_OWNERS),
    }
    if mismatch_provenance:
        provenance["bundle_sha256"] = "0" * 64

    provenance_file = bundle_dir / "PROVENANCE.json"
    provenance_file.write_text(json.dumps(provenance, sort_keys=True) + "\n", encoding="utf-8")

    sig_file = _sign_sshsig(signer_priv, bundle_file, namespace="git")
    _write_allowed_signers(allowed_signers, principal, signer_pub)

    manifest = _write_manifest(bundle_dir, [bundle_file, provenance_file, sig_file])
    if tamper_manifest:
        manifest.write_text(
            f"{'f' * 64}  {bundle_file.name}\n",
            encoding="utf-8",
        )

    return bundle_dir, allowed_signers


def _run_verify_script(
    bundle_dir: Path,
    allowed_signers: Path,
    *,
    krl_path: Path | None = None,
    expected_owner: str = "re1Lucky365",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["BUNDLE_DIR"] = str(bundle_dir)
    env["SIGN_MODE"] = "sshsig"
    env["SSH_ALLOWED_SIGNERS"] = str(allowed_signers)
    env["SSH_SIGNER_PRINCIPAL"] = "vault-signer"
    env["ALLOWED_OWNERS"] = ",".join(ALLOWED_OWNERS)
    env["EXPECTED_OWNER"] = expected_owner
    env["OFFLINE_ONLY"] = "1"
    if krl_path is not None:
        env["SSH_KRL_FILE"] = str(krl_path)
    else:
        env.pop("SSH_KRL_FILE", None)

    return subprocess.run(
        ["bash", str(VERIFY_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


def test_verify_bundle_valid_sshsig_and_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="re1Lucky365",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode == 0, f"Expected valid bundle to pass:\n{proc.stdout}\n{proc.stderr}"


def test_verify_bundle_rejects_tampered_manifest(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        tamper_manifest=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_mismatched_provenance(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        mismatch_provenance=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_unallowlisted_owner(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="untrusted-org",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="untrusted-org")
    assert proc.returncode != 0


def test_verify_bundle_rejects_revoked_krl_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    krl_path = tmp_path / "revoked.krl"
    _build_krl_for_pubkey(krl_path, pub)

    sample = bundle_dir / "adpbetty-one-way-vault.bundle"
    sig = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    if not _supports_krl_verify(allowed, krl_path, sample, sig):
        pytest.skip("ssh-keygen in this environment does not support -Y verify -r KRL checks")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=krl_path)
    assert proc.returncode != 0, "Expected revoked KRL key to fail verification"


def test_verify_bundle_rejects_untrusted_signer_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    signer_priv, signer_pub = _generate_ed25519_keypair(tmp_path / "keys", "signer")
    _, other_pub = _generate_ed25519_keypair(tmp_path / "keys", "other")
    allowed = tmp_path / "allowed_signers"

    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=signer_priv,
        signer_pub=signer_pub,
        allowed_signers=allowed,
    )
    _write_allowed_signers(allowed, "vault-signer", other_pub)

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_symlink_inside_bundle_dir(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    outside_target = tmp_path / "outside-secret.txt"
    outside_target.write_text("outside-target\n", encoding="utf-8")
    (bundle_dir / "linked-artifact.txt").symlink_to(outside_target)

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0
    assert "symlink" in f"{proc.stdout}\n{proc.stderr}".lower()


def test_verify_bundle_rejects_symlinked_krl_path(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    real_krl = tmp_path / "real.krl"
    _build_krl_for_pubkey(real_krl, pub)
    symlink_krl = tmp_path / "revoked-link.krl"
    symlink_krl.symlink_to(real_krl)

    proc = _run_verify_script(bundle_dir, allowed, krl_path=symlink_krl)
    assert proc.returncode != 0


def test_verify_bundle_rejects_symlinked_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    real_allowed = tmp_path / "allowed_signers.real"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=real_allowed,
    )

    symlink_allowed = tmp_path / "allowed_signers.link"
    symlink_allowed.symlink_to(real_allowed)

    proc = _run_verify_script(bundle_dir, symlink_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0


def test_verify_bundle_rejects_missing_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    missing_allowed = tmp_path / "does_not_exist_allowed_signers"
    proc = _run_verify_script(bundle_dir, missing_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0


def test_verify_bundle_rejects_missing_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    missing_krl = tmp_path / "does_not_exist.krl"
    proc = _run_verify_script(bundle_dir, allowed, krl_path=missing_krl)
    assert proc.returncode != 0
64def test_verify_bundle_rejects_missing_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    missing_krl = tmp_path / "does_not_exist.krl"
    assert not missing_krl.exists()

    proc = _run_verify_script(bundle_dir, allowed, krl_path=missing_krl)
    assert proc.returncode != 0, "Expected missing SSH_KRL_FILE path to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "missing" in combined.lower() or "error" in combined.lower()
def test_verify_bundle_rejects_missing_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    missing_allowed = tmp_path / "does_not_exist_allowed_signers"
    assert not missing_allowed.exists()

    proc = _run_verify_script(bundle_dir, missing_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected missing SSH_ALLOWED_SIGNERS path to fail closed"
def test_verify_bundle_rejects_symlink_inside_bundle_dir(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    outside_target = tmp_path / "outside-secret.txt"
    outside_target.write_text("outside-target\n", encoding="utf-8")
    symlink_entry = bundle_dir / "linked-artifact.txt"
    symlink_entry.symlink_to(outside_target)

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected symlink inside BUNDLE_DIR to be rejected"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "symlink" in combined.lower()


def test_verify_bundle_rejects_symlinked_krl_path(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    real_krl = tmp_path / "real.krl"
    _build_krl_for_pubkey(real_krl, pub)
    symlink_krl = tmp_path / "revoked-link.krl"
    symlink_krl.symlink_to(real_krl)

    proc = _run_verify_script(bundle_dir, allowed, krl_path=symlink_krl)
    assert proc.returncode != 0, "Expected symlinked KRL path to be rejected"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "symlink" in combined.lower()
def test_verify_bundle_rejects_symlinked_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    real_allowed = tmp_path / "allowed_signers.real"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=real_allowed,
    )

    symlink_allowed = tmp_path / "allowed_signers.link"
    symlink_allowed.symlink_to(real_allowed)

    proc = _run_verify_script(bundle_dir, symlink_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected symlinked SSH_ALLOWED_SIGNERS path to be rejected"
def test_verify_bundle_rejects_symlink_inside_bundle_dir(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    outside_target = tmp_path / "outside-secret.txt"
    outside_target.write_text("outside-target\n", encoding="utf-8")
    symlink_entry = bundle_dir / "linked-artifact.txt"
    symlink_entry.symlink_to(outside_target)

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected symlink inside BUNDLE_DIR to be rejected"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "symlink" in combined.lower()


def test_verify_bundle_rejects_symlinked_krl_path(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    real_krl = tmp_path / "real.krl"
    _build_krl_for_pubkey(real_krl, pub)
    symlink_krl = tmp_path / "revoked-link.krl"
    symlink_krl.symlink_to(real_krl)

    proc = _run_verify_script(bundle_dir, allowed, krl_path=symlink_krl)
    assert proc.returncode != 0, "Expected symlinked KRL path to be rejected"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "symlink" in combined.lower()
2--- a/scripts/verify_bundle.sh
+++ b/scripts/verify_bundle.sh
@@ -1,6 +1,73 @@
 #!/usr/bin/env bash
 set -euo pipefail
 
+BUNDLE_DIR="${BUNDLE_DIR:?BUNDLE_DIR is required}"
+SIGN_MODE="${SIGN_MODE:-sshsig}"
+ALLOWED_OWNERS="${ALLOWED_OWNERS:-re1Lucky365,adpsnake7-beep,adpbetty}"
+
+if [[ -L "$BUNDLE_DIR" || ! -d "$BUNDLE_DIR" ]]; then
+  echo "ERROR: BUNDLE_DIR must be a real directory: ${BUNDLE_DIR}" >&2
+  exit 2
+fi
+
+if find "$BUNDLE_DIR" -type l -print -quit | grep -q .; then
+  echo "ERROR: symlink found inside bundle directory: ${BUNDLE_DIR}" >&2
+  exit 2
+fi
+
+MANIFEST="${BUNDLE_DIR}/MANIFEST.sha256"
+PROVENANCE="${BUNDLE_DIR}/PROVENANCE.json"
+[[ -f "$MANIFEST" && -f "$PROVENANCE" ]] || {
+  echo "ERROR: missing MANIFEST.sha256 or PROVENANCE.json" >&2
+  exit 2
+}
+
+(
+  cd "$BUNDLE_DIR"
+  LC_ALL=C sha256sum -c --strict --quiet MANIFEST.sha256
+)
+
+BUNDLE_PATH="$(find "$BUNDLE_DIR" -maxdepth 1 -type f -name '*.bundle' | head -n 1)"
+[[ -n "$BUNDLE_PATH" && -f "${BUNDLE_PATH}.sig" ]] || {
+  echo "ERROR: missing bundle or detached signature" >&2
+  exit 2
+}
+
+ACTUAL_SHA="$(sha256sum "$BUNDLE_PATH" | awk '{print $1}')"
+python3 - "$PROVENANCE" "$ACTUAL_SHA" "${EXPECTED_OWNER:-}" "$ALLOWED_OWNERS" <<'PY'
+import json, sys
+prov_path, actual_sha, expected_owner, allowed_csv = sys.argv[1:5]
+data = json.load(open(prov_path, "r", encoding="utf-8"))
+allowed = {x.strip() for x in allowed_csv.split(",") if x.strip()}
+owner = data.get("owner", "")
+if owner not in allowed:
+    raise SystemExit(f"owner not allowlisted: {owner!r}")
+if expected_owner and owner != expected_owner:
+    raise SystemExit(f"owner mismatch: {owner!r} != {expected_owner!r}")
+if data.get("bundle_sha256") != actual_sha:
+    raise SystemExit("provenance bundle_sha256 mismatch")
+PY
+
+if [[ "$SIGN_MODE" == "sshsig" ]]; then
+  : "${SSH_ALLOWED_SIGNERS:?SSH_ALLOWED_SIGNERS is required}"
+  : "${SSH_SIGNER_PRINCIPAL:?SSH_SIGNER_PRINCIPAL is required}"
+  [[ ! -L "$SSH_ALLOWED_SIGNERS" && -f "$SSH_ALLOWED_SIGNERS" ]] || exit 2
+  VERIFY_ARGS=(
+    -Y verify
+    -f "$SSH_ALLOWED_SIGNERS"
+    -I "$SSH_SIGNER_PRINCIPAL"
+    -n git
+    -s "${BUNDLE_PATH}.sig"
+  )
+  if [[ -n "${SSH_KRL_FILE:-}" ]]; then
+    if [[ -L "$SSH_KRL_FILE" || ! -r "$SSH_KRL_FILE" ]]; then
+      echo "ERROR: unreadable or symlinked KRL file: ${SSH_KRL_FILE}" >&2
+      exit 2
+    fi
+    VERIFY_ARGS+=(-r "$SSH_KRL_FILE")
+  fi
+  ssh-keygen "${VERIFY_ARGS[@]}" < "$BUNDLE_PATH"
+else
+  gpg --batch --verify "${BUNDLE_PATH}.sig" "$BUNDLE_PATH"
+fi
+
+git bundle verify "$BUNDLE_PATH" >/dev/null
2--- a/scripts/bundle_and_mirror.sh
+++ b/scripts/bundle_and_mirror.sh
@@ -1,12 +1,70 @@
 #!/usr/bin/env bash
 set -euo pipefail
+umask 027
+
+ALLOWED_OWNERS_DEFAULT="re1Lucky365,adpsnake7-beep,adpbetty"
+ALLOWED_OWNERS="${ALLOWED_OWNERS:-$ALLOWED_OWNERS_DEFAULT}"
+DRY_RUN="${DRY_RUN:-1}"
+PUSH_MODE="${PUSH_MODE:-safe}"
+SECRET_SCAN_MODE="${SECRET_SCAN_MODE:-strict}"
+SIGN_MODE="${SIGN_MODE:-gpg}"
+
+STAGE_DIR=""
+cleanup() {
+  local rc=$?
+  if [[ -n "${STAGE_DIR:-}" && -d "${STAGE_DIR:-}" ]]; then
+    rm -rf -- "$STAGE_DIR"
+  fi
+  exit "$rc"
+}
+trap cleanup EXIT
+
+require_no_symlink_path() {
+  local p="$1"
+  local label="$2"
+  if [[ -L "$p" ]]; then
+    echo "ERROR: refusing symlink for ${label}: ${p}" >&2
+    exit 2
+  fi
+}
+
+owner_is_allowed() {
+  local owner="$1"
+  local IFS=','
+  local item
+  for item in $ALLOWED_OWNERS; do
+    item="${item//[[:space:]]/}"
+    if [[ -n "$item" && "$owner" == "$item" ]]; then
+      return 0
+    fi
+  done
+  return 1
+}
+
+extract_owner_from_remote() {
+  local url="$1"
+  local owner=""
+  if [[ "$url" =~ ^git@[^:]+:([^/]+)/[^/]+(\.git)?$ ]]; then
+    owner="${BASH_REMATCH[1]}"
+  elif [[ "$url" =~ ^https?://[^/]+/([^/]+)/[^/]+(\.git)?$ ]]; then
+    owner="${BASH_REMATCH[1]}"
+  fi
+  printf '%s' "$owner"
+}
+
+SOURCE_REPO="${SOURCE_REPO:?SOURCE_REPO is required}"
+REPO_NAME="${REPO_NAME:?REPO_NAME is required}"
+OUT_ROOT="${OUT_ROOT:?OUT_ROOT is required}"
+
+require_no_symlink_path "$SOURCE_REPO" "SOURCE_REPO"
+require_no_symlink_path "$OUT_ROOT" "OUT_ROOT"
+
+if find "$SOURCE_REPO" -path '*/.git' -prune -o -type l -print -quit | grep -q .; then
+  echo "ERROR: symlink detected inside tracked/source tree: ${SOURCE_REPO}" >&2
+  exit 2
+fi
+
+if [[ "$SECRET_SCAN_MODE" == "strict" ]]; then
+  # Offline scan over tracked files only; .gitignore'd local files are excluded.
+  if git -C "$SOURCE_REPO" grep -nE -- '(BEGIN (OPENSSH|RSA|EC|DSA) PRIVATE KEY|ghp_[A-Za-z0-9]{36}|AKIA[0-9A-Z]{16})' -- ':!.gitignore' >/dev/null 2>&1; then
+    echo "Offline secret scan blocked bundle export" >&2
+    exit 3
+  fi
+  echo "Offline secret scan passed (builtin-regex)"
+fi
+
+mkdir -p -- "$OUT_ROOT"
+STAGE_DIR="$(mktemp -d "${OUT_ROOT}/.stage.${REPO_NAME}.XXXXXX")"
+BUNDLE_FILE="${STAGE_DIR}/${REPO_NAME}.bundle"
+git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all
+
+BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print $1}')"
+OWNER="${EXPECTED_OWNER:-re1Lucky365}"
+if ! owner_is_allowed "$OWNER"; then
+  echo "ERROR: owner not in allowlist: ${OWNER}" >&2
+  exit 4
+fi
+
+cat > "${STAGE_DIR}/PROVENANCE.json" <<EOF
+{"schema_version":1,"owner":"${OWNER}","repo":"${REPO_NAME}","bundle_sha256":"${BUNDLE_SHA}"}
+EOF
+
+if [[ "$SIGN_MODE" == "sshsig" ]]; then
+  : "${SSH_SIGNING_KEY:?SSH_SIGNING_KEY is required for sshsig}"
+  require_no_symlink_path "$SSH_SIGNING_KEY" "SSH_SIGNING_KEY"
+  ssh-keygen -Y sign -f "$SSH_SIGNING_KEY" -n git "$BUNDLE_FILE"
+else
+  gpg --batch --yes --detach-sign --output "${BUNDLE_FILE}.sig" "$BUNDLE_FILE"
+fi
+
+(
+  cd "$STAGE_DIR"
+  LC_ALL=C sha256sum "${REPO_NAME}.bundle" "PROVENANCE.json" "${REPO_NAME}.bundle.sig" > MANIFEST.sha256
+)
+chmod 0440 "${STAGE_DIR}/MANIFEST.sha256" "${STAGE_DIR}/PROVENANCE.json" "${STAGE_DIR}/${REPO_NAME}.bundle.sig"
+
+FINAL_DIR="${OUT_ROOT}/${REPO_NAME}-$(date -u +%Y%m%dT%H%M%SZ)"
+require_no_symlink_path "$FINAL_DIR" "FINAL_DIR"
+mv -- "$STAGE_DIR" "$FINAL_DIR"
+STAGE_DIR=""
+
+if [[ -n "${MIRROR_REMOTE_URL:-}" ]]; then
+  REMOTE_OWNER="$(extract_owner_from_remote "$MIRROR_REMOTE_URL")"
+  if [[ -z "$REMOTE_OWNER" ]] || ! owner_is_allowed "$REMOTE_OWNER"; then
+    echo "ERROR: refusing mirror push to unallowlisted remote owner: ${REMOTE_OWNER:-<unknown>}" >&2
+    exit 5
+  fi
+  if [[ "$DRY_RUN" == "1" ]]; then
+    echo "DRY_RUN=1: skipping push to ${MIRROR_REMOTE_URL} (owner=${REMOTE_OWNER}, mode=${PUSH_MODE})"
+  elif [[ "$PUSH_MODE" == "mirror" ]]; then
+    git -C "$SOURCE_REPO" push --prune --mirror "$MIRROR_REMOTE_URL"
+  else
+    git -C "$SOURCE_REPO" push --atomic "$MIRROR_REMOTE_URL" 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
+  fi
+fi
2--- a/scripts/bundle_and_mirror.sh
+++ b/scripts/bundle_and_mirror.sh
@@ -1,12 +1,70 @@
 #!/usr/bin/env bash
 set -euo pipefail
+umask 027
+
+ALLOWED_OWNERS_DEFAULT="re1Lucky365,adpsnake7-beep,adpbetty"
+ALLOWED_OWNERS="${ALLOWED_OWNERS:-$ALLOWED_OWNERS_DEFAULT}"
+DRY_RUN="${DRY_RUN:-1}"
+PUSH_MODE="${PUSH_MODE:-safe}"
+SECRET_SCAN_MODE="${SECRET_SCAN_MODE:-strict}"
+SIGN_MODE="${SIGN_MODE:-gpg}"
+
+STAGE_DIR=""
+cleanup() {
+  local rc=$?
+  if [[ -n "${STAGE_DIR:-}" && -d "${STAGE_DIR:-}" ]]; then
+    rm -rf -- "$STAGE_DIR"
+  fi
+  exit "$rc"
+}
+trap cleanup EXIT
+
+require_no_symlink_path() {
+  local p="$1"
+  local label="$2"
+  if [[ -L "$p" ]]; then
+    echo "ERROR: refusing symlink for ${label}: ${p}" >&2
+    exit 2
+  fi
+}
+
+owner_is_allowed() {
+  local owner="$1"
+  local IFS=','
+  local item
+  for item in $ALLOWED_OWNERS; do
+    item="${item//[[:space:]]/}"
+    if [[ -n "$item" && "$owner" == "$item" ]]; then
+      return 0
+    fi
+  done
+  return 1
+}
+
+extract_owner_from_remote() {
+  local url="$1"
+  local owner=""
+  if [[ "$url" =~ ^git@[^:]+:([^/]+)/[^/]+(\.git)?$ ]]; then
+    owner="${BASH_REMATCH[1]}"
+  elif [[ "$url" =~ ^https?://[^/]+/([^/]+)/[^/]+(\.git)?$ ]]; then
+    owner="${BASH_REMATCH[1]}"
+  fi
+  printf '%s' "$owner"
+}
+
+SOURCE_REPO="${SOURCE_REPO:?SOURCE_REPO is required}"
+REPO_NAME="${REPO_NAME:?REPO_NAME is required}"
+OUT_ROOT="${OUT_ROOT:?OUT_ROOT is required}"
+
+require_no_symlink_path "$SOURCE_REPO" "SOURCE_REPO"
+require_no_symlink_path "$OUT_ROOT" "OUT_ROOT"
+
+if find "$SOURCE_REPO" -path '*/.git' -prune -o -type l -print -quit | grep -q .; then
+  echo "ERROR: symlink detected inside tracked/source tree: ${SOURCE_REPO}" >&2
+  exit 2
+fi
+
+if [[ "$SECRET_SCAN_MODE" == "strict" ]]; then
+  # Offline scan over tracked files only; .gitignore'd local files are excluded.
+  if git -C "$SOURCE_REPO" grep -nE -- '(BEGIN (OPENSSH|RSA|EC|DSA) PRIVATE KEY|ghp_[A-Za-z0-9]{36}|AKIA[0-9A-Z]{16})' -- ':!.gitignore' >/dev/null 2>&1; then
+    echo "Offline secret scan blocked bundle export" >&2
+    exit 3
+  fi
+  echo "Offline secret scan passed (builtin-regex)"
+fi
+
+mkdir -p -- "$OUT_ROOT"
+STAGE_DIR="$(mktemp -d "${OUT_ROOT}/.stage.${REPO_NAME}.XXXXXX")"
+BUNDLE_FILE="${STAGE_DIR}/${REPO_NAME}.bundle"
+git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all
+
+BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print $1}')"
+OWNER="${EXPECTED_OWNER:-re1Lucky365}"
+if ! owner_is_allowed "$OWNER"; then
+  echo "ERROR: owner not in allowlist: ${OWNER}" >&2
+  exit 4
+fi
+
+cat > "${STAGE_DIR}/PROVENANCE.json" <<EOF
+{"schema_version":1,"owner":"${OWNER}","repo":"${REPO_NAME}","bundle_sha256":"${BUNDLE_SHA}"}
+EOF
+
+if [[ "$SIGN_MODE" == "sshsig" ]]; then
+  : "${SSH_SIGNING_KEY:?SSH_SIGNING_KEY is required for sshsig}"
+  require_no_symlink_path "$SSH_SIGNING_KEY" "SSH_SIGNING_KEY"
+  ssh-keygen -Y sign -f "$SSH_SIGNING_KEY" -n git "$BUNDLE_FILE"
+else
+  gpg --batch --yes --detach-sign --output "${BUNDLE_FILE}.sig" "$BUNDLE_FILE"
+fi
+
+(
+  cd "$STAGE_DIR"
+  LC_ALL=C sha256sum "${REPO_NAME}.bundle" "PROVENANCE.json" "${REPO_NAME}.bundle.sig" > MANIFEST.sha256
+)
+chmod 0440 "${STAGE_DIR}/MANIFEST.sha256" "${STAGE_DIR}/PROVENANCE.json" "${STAGE_DIR}/${REPO_NAME}.bundle.sig"
+
+FINAL_DIR="${OUT_ROOT}/${REPO_NAME}-$(date -u +%Y%m%dT%H%M%SZ)"
+require_no_symlink_path "$FINAL_DIR" "FINAL_DIR"
+mv -- "$STAGE_DIR" "$FINAL_DIR"
+STAGE_DIR=""
+
+if [[ -n "${MIRROR_REMOTE_URL:-}" ]]; then
+  REMOTE_OWNER="$(extract_owner_from_remote "$MIRROR_REMOTE_URL")"
+  if [[ -z "$REMOTE_OWNER" ]] || ! owner_is_allowed "$REMOTE_OWNER"; then
+    echo "ERROR: refusing mirror push to unallowlisted remote owner: ${REMOTE_OWNER:-<unknown>}" >&2
+    exit 5
+  fi
+  if [[ "$DRY_RUN" == "1" ]]; then
+    echo "DRY_RUN=1: skipping push to ${MIRROR_REMOTE_URL} (owner=${REMOTE_OWNER}, mode=${PUSH_MODE})"
+  elif [[ "$PUSH_MODE" == "mirror" ]]; then
+    git -C "$SOURCE_REPO" push --prune --mirror "$MIRROR_REMOTE_URL"
+  else
+    git -C "$SOURCE_REPO" push --atomic "$MIRROR_REMOTE_URL" 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
+  fi
+fi
3# SPDX-License-Identifier: MIT OR Apache-2.0
"""Offline pytest coverage for scripts/verify_bundle.sh with real SSHSIG and KRL checks."""

from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"
ALLOWED_OWNERS = ("re1Lucky365", "adpsnake7-beep", "adpbetty")


def _sha256_file(path: Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()


def _write_manifest(bundle_dir: Path, files: list[Path]) -> Path:
    manifest = bundle_dir / "MANIFEST.sha256"
    lines = [f"{_sha256_file(p)}  {p.name}" for p in sorted(files, key=lambda item: item.name)]
    manifest.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest


def _generate_ed25519_keypair(key_dir: Path, name: str) -> tuple[Path, Path]:
    key_dir.mkdir(parents=True, exist_ok=True)
    priv = key_dir / name
    pub = Path(f"{priv}.pub")
    subprocess.run(
        ["ssh-keygen", "-t", "ed25519", "-N", "", "-C", f"{name}@local.invalid", "-f", str(priv)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert pub.is_file()
    return priv, pub


def _write_allowed_signers(path: Path, principal: str, pub_key_path: Path) -> None:
    pub_line = pub_key_path.read_text(encoding="utf-8").strip()
    parts = pub_line.split()
    key_type, key_b64 = parts[0], parts[1]
    path.write_text(f'{principal} namespaces="git" {key_type} {key_b64}\n', encoding="utf-8")


def _sign_sshsig(priv_key: Path, target: Path, namespace: str = "git") -> Path:
    subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "sign",
            "-f",
            str(priv_key),
            "-n",
            namespace,
            str(target),
        ],
        check=True,
        capture_output=True,
        text=True,
    )
    sig_path = Path(f"{target}.sig")
    assert sig_path.is_file(), f"Expected SSHSIG file at {sig_path}"
    return sig_path


def _build_krl_for_pubkey(krl_path: Path, pub_key_path: Path) -> None:
    subprocess.run(
        ["ssh-keygen", "-k", "-f", str(krl_path), str(pub_key_path)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert krl_path.is_file()


def _supports_krl_verify(allowed_signers: Path, krl_path: Path, sample_file: Path, sig_file: Path) -> bool:
    proc = subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "verify",
            "-f",
            str(allowed_signers),
            "-I",
            "vault-signer",
            "-n",
            "git",
            "-r",
            str(krl_path),
            "-s",
            str(sig_file),
        ],
        input=sample_file.read_bytes(),
        capture_output=True,
    )
    stderr = proc.stderr.decode("utf-8", errors="replace")
    if "unknown option -- r" in stderr or "invalid option -- 'r'" in stderr:
        return False
    return True


def _build_bundle_dir(
    tmp_path: Path,
    *,
    owner: str = "re1Lucky365",
    repo: str = "adpbetty-one-way-vault",
    signer_priv: Path,
    signer_pub: Path,
    allowed_signers: Path,
    principal: str = "vault-signer",
    tamper_manifest: bool = False,
    mismatch_provenance: bool = False,
) -> tuple[Path, Path]:
    bundle_dir = tmp_path / "bundle"
    bundle_dir.mkdir(parents=True, exist_ok=True)

    bundle_file = bundle_dir / f"{repo}.bundle"
    bundle_file.write_bytes(b"GITBUNDLE-TEST-PAYLOAD-v1\n")

    provenance = {
        "schema_version": 1,
        "owner": owner,
        "repo": repo,
        "signer_principal": principal,
        "bundle_sha256": _sha256_file(bundle_file),
        "allowed_owners": list(ALLOWED_OWNERS),
    }
    if mismatch_provenance:
        provenance["bundle_sha256"] = "0" * 64

    provenance_file = bundle_dir / "PROVENANCE.json"
    provenance_file.write_text(json.dumps(provenance, sort_keys=True) + "\n", encoding="utf-8")

    sig_file = _sign_sshsig(signer_priv, bundle_file, namespace="git")
    _write_allowed_signers(allowed_signers, principal, signer_pub)

    manifest = _write_manifest(bundle_dir, [bundle_file, provenance_file, sig_file])
    if tamper_manifest:
        manifest.write_text(
            f"{'f' * 64}  {bundle_file.name}\n",
            encoding="utf-8",
        )

    return bundle_dir, allowed_signers


def _run_verify_script(
    bundle_dir: Path,
    allowed_signers: Path,
    *,
    krl_path: Path | None = None,
    expected_owner: str = "re1Lucky365",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["BUNDLE_DIR"] = str(bundle_dir)
    env["SIGN_MODE"] = "sshsig"
    env["SSH_ALLOWED_SIGNERS"] = str(allowed_signers)
    env["SSH_SIGNER_PRINCIPAL"] = "vault-signer"
    env["ALLOWED_OWNERS"] = ",".join(ALLOWED_OWNERS)
    env["EXPECTED_OWNER"] = expected_owner
    env["OFFLINE_ONLY"] = "1"
    if krl_path is not None:
        env["SSH_KRL_FILE"] = str(krl_path)
    else:
        env.pop("SSH_KRL_FILE", None)

    return subprocess.run(
        ["bash", str(VERIFY_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


def test_verify_bundle_valid_sshsig_and_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="re1Lucky365",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode == 0, f"Expected valid bundle to pass:\n{proc.stdout}\n{proc.stderr}"


def test_verify_bundle_rejects_tampered_manifest(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        tamper_manifest=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_mismatched_provenance(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        mismatch_provenance=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_unallowlisted_owner(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="untrusted-org",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="untrusted-org")
    assert proc.returncode != 0


def test_verify_bundle_rejects_revoked_krl_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    krl_path = tmp_path / "revoked.krl"
    _build_krl_for_pubkey(krl_path, pub)

    sample = bundle_dir / "adpbetty-one-way-vault.bundle"
    sig = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    if not _supports_krl_verify(allowed, krl_path, sample, sig):
        pytest.skip("ssh-keygen in this environment does not support -Y verify -r KRL checks")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=krl_path)
    assert proc.returncode != 0, "Expected revoked KRL key to fail verification"


def test_verify_bundle_rejects_untrusted_signer_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    signer_priv, signer_pub = _generate_ed25519_keypair(tmp_path / "keys", "signer")
    _, other_pub = _generate_ed25519_keypair(tmp_path / "keys", "other")
    allowed = tmp_path / "allowed_signers"

    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=signer_priv,
        signer_pub=signer_pub,
        allowed_signers=allowed,
    )
    # Replace allowed_signers with a different key so signature verification must fail.
    _write_allowed_signers(allowed, "vault-signer", other_pub)

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0
3--- a/scripts/bundle_and_mirror.sh
+++ b/scripts/bundle_and_mirror.sh
@@ -1,12 +1,70 @@
 #!/usr/bin/env bash
 set -euo pipefail
+umask 027
+
+ALLOWED_OWNERS_DEFAULT="re1Lucky365,adpsnake7-beep,adpbetty"
+ALLOWED_OWNERS="${ALLOWED_OWNERS:-$ALLOWED_OWNERS_DEFAULT}"
+DRY_RUN="${DRY_RUN:-1}"
+PUSH_MODE="${PUSH_MODE:-safe}"
+SECRET_SCAN_MODE="${SECRET_SCAN_MODE:-strict}"
+SIGN_MODE="${SIGN_MODE:-gpg}"
+
+STAGE_DIR=""
+cleanup() {
+  local rc=$?
+  if [[ -n "${STAGE_DIR:-}" && -d "${STAGE_DIR:-}" ]]; then
+    rm -rf -- "$STAGE_DIR"
+  fi
+  exit "$rc"
+}
+trap cleanup EXIT
+
+require_no_symlink_path() {
+  local p="$1"
+  local label="$2"
+  if [[ -L "$p" ]]; then
+    echo "ERROR: refusing symlink for ${label}: ${p}" >&2
+    exit 2
+  fi
+}
+
+owner_is_allowed() {
+  local owner="$1"
+  local IFS=','
+  local item
+  for item in $ALLOWED_OWNERS; do
+    item="${item//[[:space:]]/}"
+    if [[ -n "$item" && "$owner" == "$item" ]]; then
+      return 0
+    fi
+  done
+  return 1
+}
+
+extract_owner_from_remote() {
+  local url="$1"
+  local owner=""
+  if [[ "$url" =~ ^git@[^:]+:([^/]+)/[^/]+(\.git)?$ ]]; then
+    owner="${BASH_REMATCH[1]}"
+  elif [[ "$url" =~ ^https?://[^/]+/([^/]+)/[^/]+(\.git)?$ ]]; then
+    owner="${BASH_REMATCH[1]}"
+  fi
+  printf '%s' "$owner"
+}
+
+SOURCE_REPO="${SOURCE_REPO:?SOURCE_REPO is required}"
+REPO_NAME="${REPO_NAME:?REPO_NAME is required}"
+OUT_ROOT="${OUT_ROOT:?OUT_ROOT is required}"
+
+require_no_symlink_path "$SOURCE_REPO" "SOURCE_REPO"
+require_no_symlink_path "$OUT_ROOT" "OUT_ROOT"
+
+if find "$SOURCE_REPO" -path '*/.git' -prune -o -type l -print -quit | grep -q .; then
+  echo "ERROR: symlink detected inside tracked/source tree: ${SOURCE_REPO}" >&2
+  exit 2
+fi
+
+if [[ "$SECRET_SCAN_MODE" == "strict" ]]; then
+  # Offline scan over tracked files only; .gitignore'd local files are excluded.
+  if git -C "$SOURCE_REPO" grep -nE -- '(BEGIN (OPENSSH|RSA|EC|DSA) PRIVATE KEY|ghp_[A-Za-z0-9]{36}|AKIA[0-9A-Z]{16})' -- ':!.gitignore' >/dev/null 2>&1; then
+    echo "Offline secret scan blocked bundle export" >&2
+    exit 3
+  fi
+  echo "Offline secret scan passed (builtin-regex)"
+fi
+
+mkdir -p -- "$OUT_ROOT"
+STAGE_DIR="$(mktemp -d "${OUT_ROOT}/.stage.${REPO_NAME}.XXXXXX")"
+BUNDLE_FILE="${STAGE_DIR}/${REPO_NAME}.bundle"
+git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all
+
+BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print $1}')"
+OWNER="${EXPECTED_OWNER:-re1Lucky365}"
+if ! owner_is_allowed "$OWNER"; then
+  echo "ERROR: owner not in allowlist: ${OWNER}" >&2
+  exit 4
+fi
+
+cat > "${STAGE_DIR}/PROVENANCE.json" <<EOF
+{"schema_version":1,"owner":"${OWNER}","repo":"${REPO_NAME}","bundle_sha256":"${BUNDLE_SHA}"}
+EOF
+
+if [[ "$SIGN_MODE" == "sshsig" ]]; then
+  : "${SSH_SIGNING_KEY:?SSH_SIGNING_KEY is required for sshsig}"
+  require_no_symlink_path "$SSH_SIGNING_KEY" "SSH_SIGNING_KEY"
+  ssh-keygen -Y sign -f "$SSH_SIGNING_KEY" -n git "$BUNDLE_FILE"
+else
+  gpg --batch --yes --detach-sign --output "${BUNDLE_FILE}.sig" "$BUNDLE_FILE"
+fi
+
+(
+  cd "$STAGE_DIR"
+  LC_ALL=C sha256sum "${REPO_NAME}.bundle" "PROVENANCE.json" "${REPO_NAME}.bundle.sig" > MANIFEST.sha256
+)
+chmod 0440 "${STAGE_DIR}/MANIFEST.sha256" "${STAGE_DIR}/PROVENANCE.json" "${STAGE_DIR}/${REPO_NAME}.bundle.sig"
+
+FINAL_DIR="${OUT_ROOT}/${REPO_NAME}-$(date -u +%Y%m%dT%H%M%SZ)"
+require_no_symlink_path "$FINAL_DIR" "FINAL_DIR"
+mv -- "$STAGE_DIR" "$FINAL_DIR"
+STAGE_DIR=""
+
+if [[ -n "${MIRROR_REMOTE_URL:-}" ]]; then
+  REMOTE_OWNER="$(extract_owner_from_remote "$MIRROR_REMOTE_URL")"
+  if [[ -z "$REMOTE_OWNER" ]] || ! owner_is_allowed "$REMOTE_OWNER"; then
+    echo "ERROR: refusing mirror push to unallowlisted remote owner: ${REMOTE_OWNER:-<unknown>}" >&2
+    exit 5
+  fi
+  if [[ "$DRY_RUN" == "1" ]]; then
+    echo "DRY_RUN=1: skipping push to ${MIRROR_REMOTE_URL} (owner=${REMOTE_OWNER}, mode=${PUSH_MODE})"
+  elif [[ "$PUSH_MODE" == "mirror" ]]; then
+    git -C "$SOURCE_REPO" push --prune --mirror "$MIRROR_REMOTE_URL"
+  else
+    git -C "$SOURCE_REPO" push --atomic "$MIRROR_REMOTE_URL" 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
+  fi
+fi
5# SPDX-License-Identifier: MIT OR Apache-2.0
"""Offline pytest coverage for scripts/verify_bundle.sh with real SSHSIG and KRL checks."""

from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"
ALLOWED_OWNERS = ("re1Lucky365", "adpsnake7-beep", "adpbetty")


def _sha256_file(path: Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()


def _write_manifest(bundle_dir: Path, files: list[Path]) -> Path:
    manifest = bundle_dir / "MANIFEST.sha256"
    lines = [f"{_sha256_file(p)}  {p.name}" for p in sorted(files, key=lambda item: item.name)]
    manifest.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest


def _generate_ed25519_keypair(key_dir: Path, name: str) -> tuple[Path, Path]:
    key_dir.mkdir(parents=True, exist_ok=True)
    priv = key_dir / name
    pub = Path(f"{priv}.pub")
    subprocess.run(
        ["ssh-keygen", "-t", "ed25519", "-N", "", "-C", f"{name}@local.invalid", "-f", str(priv)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert pub.is_file()
    return priv, pub


def _write_allowed_signers(path: Path, principal: str, pub_key_path: Path) -> None:
    pub_line = pub_key_path.read_text(encoding="utf-8").strip()
    parts = pub_line.split()
    key_type, key_b64 = parts[0], parts[1]
    path.write_text(f'{principal} namespaces="git" {key_type} {key_b64}\n', encoding="utf-8")


def _sign_sshsig(priv_key: Path, target: Path, namespace: str = "git") -> Path:
    subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "sign",
            "-f",
            str(priv_key),
            "-n",
            namespace,
            str(target),
        ],
        check=True,
        capture_output=True,
        text=True,
    )
    sig_path = Path(f"{target}.sig")
    assert sig_path.is_file(), f"Expected SSHSIG file at {sig_path}"
    return sig_path


def _build_krl_for_pubkey(krl_path: Path, pub_key_path: Path) -> None:
    subprocess.run(
        ["ssh-keygen", "-k", "-f", str(krl_path), str(pub_key_path)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert krl_path.is_file()


def _supports_krl_verify(allowed_signers: Path, krl_path: Path, sample_file: Path, sig_file: Path) -> bool:
    proc = subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "verify",
            "-f",
            str(allowed_signers),
            "-I",
            "vault-signer",
            "-n",
            "git",
            "-r",
            str(krl_path),
            "-s",
            str(sig_file),
        ],
        input=sample_file.read_bytes(),
        capture_output=True,
    )
    stderr = proc.stderr.decode("utf-8", errors="replace")
    if "unknown option -- r" in stderr or "invalid option -- 'r'" in stderr:
        return False
    return True


def _build_bundle_dir(
    tmp_path: Path,
    *,
    owner: str = "re1Lucky365",
    repo: str = "adpbetty-one-way-vault",
    signer_priv: Path,
    signer_pub: Path,
    allowed_signers: Path,
    principal: str = "vault-signer",
    tamper_manifest: bool = False,
    mismatch_provenance: bool = False,
) -> tuple[Path, Path]:
    bundle_dir = tmp_path / "bundle"
    bundle_dir.mkdir(parents=True, exist_ok=True)

    bundle_file = bundle_dir / f"{repo}.bundle"
    bundle_file.write_bytes(b"GITBUNDLE-TEST-PAYLOAD-v1\n")

    provenance = {
        "schema_version": 1,
        "owner": owner,
        "repo": repo,
        "signer_principal": principal,
        "bundle_sha256": _sha256_file(bundle_file),
        "allowed_owners": list(ALLOWED_OWNERS),
    }
    if mismatch_provenance:
        provenance["bundle_sha256"] = "0" * 64

    provenance_file = bundle_dir / "PROVENANCE.json"
    provenance_file.write_text(json.dumps(provenance, sort_keys=True) + "\n", encoding="utf-8")

    sig_file = _sign_sshsig(signer_priv, bundle_file, namespace="git")
    _write_allowed_signers(allowed_signers, principal, signer_pub)

    manifest = _write_manifest(bundle_dir, [bundle_file, provenance_file, sig_file])
    if tamper_manifest:
        manifest.write_text(
            f"{'f' * 64}  {bundle_file.name}\n",
            encoding="utf-8",
        )

    return bundle_dir, allowed_signers


def _run_verify_script(
    bundle_dir: Path,
    allowed_signers: Path,
    *,
    krl_path: Path | None = None,
    expected_owner: str = "re1Lucky365",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["BUNDLE_DIR"] = str(bundle_dir)
    env["SIGN_MODE"] = "sshsig"
    env["SSH_ALLOWED_SIGNERS"] = str(allowed_signers)
    env["SSH_SIGNER_PRINCIPAL"] = "vault-signer"
    env["ALLOWED_OWNERS"] = ",".join(ALLOWED_OWNERS)
    env["EXPECTED_OWNER"] = expected_owner
    env["OFFLINE_ONLY"] = "1"
    if krl_path is not None:
        env["SSH_KRL_FILE"] = str(krl_path)
    else:
        env.pop("SSH_KRL_FILE", None)

    return subprocess.run(
        ["bash", str(VERIFY_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


def test_verify_bundle_valid_sshsig_and_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="re1Lucky365",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode == 0, f"Expected valid bundle to pass:\n{proc.stdout}\n{proc.stderr}"


def test_verify_bundle_rejects_tampered_manifest(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        tamper_manifest=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_mismatched_provenance(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        mismatch_provenance=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_unallowlisted_owner(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="untrusted-org",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="untrusted-org")
    assert proc.returncode != 0


def test_verify_bundle_rejects_revoked_krl_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    krl_path = tmp_path / "revoked.krl"
    _build_krl_for_pubkey(krl_path, pub)

    sample = bundle_dir / "adpbetty-one-way-vault.bundle"
    sig = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    if not _supports_krl_verify(allowed, krl_path, sample, sig):
        pytest.skip("ssh-keygen in this environment does not support -Y verify -r KRL checks")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=krl_path)
    assert proc.returncode != 0, "Expected revoked KRL key to fail verification"


def test_verify_bundle_rejects_untrusted_signer_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    signer_priv, signer_pub = _generate_ed25519_keypair(tmp_path / "keys", "signer")
    _, other_pub = _generate_ed25519_keypair(tmp_path / "keys", "other")
    allowed = tmp_path / "allowed_signers"

    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=signer_priv,
        signer_pub=signer_pub,
        allowed_signers=allowed,
    )
    # Replace allowed_signers with a different key so signature verification must fail.
    _write_allowed_signers(allowed, "vault-signer", other_pub)

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0
5from __future__ import annotations

import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
BUNDLE_SCRIPT = REPO_ROOT / "scripts" / "bundle_and_mirror.sh"


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim so signing/verification never needs a keyring."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        'out=""\n'
        'sig=""\n'
        'data=""\n'
        'mode=""\n'
        "while [[ $# -gt 0 ]]; do\n"
        '  case "$1" in\n'
        '    --detach-sign) mode="sign"; shift ;;\n'
        '    --verify) mode="verify"; shift; sig="${1:-}"; data="${2:-}"; break ;;\n'
        '    --output) shift; out="${1:-}"; shift ;;\n'
        '    --batch|--yes|--armor|--no-tty) shift ;;\n'
        "    *) shift ;;\n"
        "  esac\n"
        "done\n"
        'if [[ "$mode" == "sign" ]]; then\n'
        '  [[ -n "$out" ]] || exit 1\n'
        '  printf "VALID-OFFLINE-GPG-SIG\\n" > "$out"\n'
        "  exit 0\n"
        "fi\n"
        'if [[ "$mode" == "verify" ]]; then\n'
        '  [[ -n "$sig" && -f "$sig" ]] || exit 1\n'
        '  [[ -n "$data" && -f "$data" ]] || exit 1\n'
        '  grep -q "^VALID-OFFLINE-GPG-SIG$" "$sig"\n'
        "  exit 0\n"
        "fi\n"
        "exit 1\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _init_repo_with_file(repo_dir: Path, rel_name: str, content: str) -> None:
    repo_dir.mkdir(parents=True, exist_ok=True)
    subprocess.run(["git", "init", "-b", "main"], cwd=repo_dir, check=True, capture_output=True)
    for key, val in (
        ("user.email", "test@example.invalid"),
        ("user.name", "Vault Test"),
        ("commit.gpgsign", "false"),
    ):
        subprocess.run(
            ["git", "config", key, val],
            cwd=repo_dir,
            check=True,
            capture_output=True,
        )
    target = repo_dir / rel_name
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(content, encoding="utf-8")
    subprocess.run(["git", "add", rel_name], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add fixture file"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )


def _run_bundle_script(
    source_repo: Path,
    out_root: Path,
    fake_bin: Path,
    scan_mode: str = "strict",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    env["SOURCE_REPO"] = str(source_repo)
    env["REPO_NAME"] = "adpbetty-one-way-vault"
    env["OUT_ROOT"] = str(out_root)
    env["SIGN_MODE"] = "gpg"
    env["SECRET_SCAN_MODE"] = scan_mode
    env["SECRET_SCAN_ENGINE"] = "builtin"
    env["REQUIRE_EXTERNAL_SCANNER"] = "0"
    env["DRY_RUN"] = "1"
    env["GIT_TERMINAL_PROMPT"] = "0"
    return subprocess.run(
        ["bash", str(BUNDLE_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


@pytest.mark.parametrize(
    ("case_name", "rel_path", "secret_payload"),
    [
        (
            "private-key-pem",
            "keys/id_rsa",
            "-----BEGIN OPENSSH PRIVATE KEY-----\nfake-key-material\n-----END OPENSSH PRIVATE KEY-----\n",
        ),
        (
            "github-pat",
            "config/token.txt",
            "ghp_1234567890abcdefghijklmnopqrstuvwx\n",
        ),
        (
            "aws-access-key",
            "config/aws.env",
            "AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n",
        ),
    ],
)
def test_bundle_script_blocks_export_on_tracked_secret(
    tmp_path: Path,
    case_name: str,
    rel_path: str,
    secret_payload: str,
):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / f"repo-{case_name}"
    out_root = tmp_path / f"exports-{case_name}"
    _init_repo_with_file(repo_dir, rel_path, secret_payload)

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode != 0, f"Expected export to fail for {case_name}"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Offline secret scan blocked bundle export" in combined
    created_dirs = list(out_root.iterdir()) if out_root.exists() else []
    assert created_dirs == [], f"Expected no bundle export dir on block, got: {created_dirs}"


def test_bundle_script_allows_clean_repo_export(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-clean"
    out_root = tmp_path / "exports-clean"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected clean export to pass, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    export_dir = created_dirs[0]
    assert (export_dir / "MANIFEST.sha256").is_file()
    if (export_dir / "PROVENANCE.json").exists():
        assert (export_dir / "PROVENANCE.json").stat().st_size > 0


def test_bundle_script_ignores_untracked_ignored_files(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-ignored"
    out_root = tmp_path / "exports-ignored"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    gitignore = repo_dir / ".gitignore"
    gitignore.write_text(".env.local\nsecrets/\n", encoding="utf-8")
    subprocess.run(["git", "add", ".gitignore"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add gitignore"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )

    (repo_dir / ".env.local").write_text("AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n", encoding="utf-8")
    ignored_key = repo_dir / "secrets" / "local_key.pem"
    ignored_key.parent.mkdir(parents=True, exist_ok=True)
    ignored_key.write_text(
        "-----BEGIN OPENSSH PRIVATE KEY-----\nlocal-only\n-----END OPENSSH PRIVATE KEY-----\n",
        encoding="utf-8",
    )

    check_ignore = subprocess.run(
        ["git", "check-ignore", "--quiet", ".env.local", "secrets/local_key.pem"],
        cwd=repo_dir,
        capture_output=True,
    )
    assert check_ignore.returncode == 0, "Expected fixture files to be git-ignored"

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected export to pass despite ignored files, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()
5from __future__ import annotations

import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
BUNDLE_SCRIPT = REPO_ROOT / "scripts" / "bundle_and_mirror.sh"


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim so signing/verification never needs a keyring."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        'out=""\n'
        'sig=""\n'
        'data=""\n'
        'mode=""\n'
        "while [[ $# -gt 0 ]]; do\n"
        '  case "$1" in\n'
        '    --detach-sign) mode="sign"; shift ;;\n'
        '    --verify) mode="verify"; shift; sig="${1:-}"; data="${2:-}"; break ;;\n'
        '    --output) shift; out="${1:-}"; shift ;;\n'
        '    --batch|--yes|--armor|--no-tty) shift ;;\n'
        "    *) shift ;;\n"
        "  esac\n"
        "done\n"
        'if [[ "$mode" == "sign" ]]; then\n'
        '  [[ -n "$out" ]] || exit 1\n'
        '  printf "VALID-OFFLINE-GPG-SIG\\n" > "$out"\n'
        "  exit 0\n"
        "fi\n"
        'if [[ "$mode" == "verify" ]]; then\n'
        '  [[ -n "$sig" && -f "$sig" ]] || exit 1\n'
        '  [[ -n "$data" && -f "$data" ]] || exit 1\n'
        '  grep -q "^VALID-OFFLINE-GPG-SIG$" "$sig"\n'
        "  exit 0\n"
        "fi\n"
        "exit 1\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _init_repo_with_file(repo_dir: Path, rel_name: str, content: str) -> None:
    repo_dir.mkdir(parents=True, exist_ok=True)
    subprocess.run(["git", "init", "-b", "main"], cwd=repo_dir, check=True, capture_output=True)
    for key, val in (
        ("user.email", "test@example.invalid"),
        ("user.name", "Vault Test"),
        ("commit.gpgsign", "false"),
    ):
        subprocess.run(
            ["git", "config", key, val],
            cwd=repo_dir,
            check=True,
            capture_output=True,
        )
    target = repo_dir / rel_name
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(content, encoding="utf-8")
    subprocess.run(["git", "add", rel_name], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add fixture file"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )


def _run_bundle_script(
    source_repo: Path,
    out_root: Path,
    fake_bin: Path,
    scan_mode: str = "strict",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    env["SOURCE_REPO"] = str(source_repo)
    env["REPO_NAME"] = "adpbetty-one-way-vault"
    env["OUT_ROOT"] = str(out_root)
    env["SIGN_MODE"] = "gpg"
    env["SECRET_SCAN_MODE"] = scan_mode
    env["SECRET_SCAN_ENGINE"] = "builtin"
    env["REQUIRE_EXTERNAL_SCANNER"] = "0"
    env["DRY_RUN"] = "1"
    env["GIT_TERMINAL_PROMPT"] = "0"
    return subprocess.run(
        ["bash", str(BUNDLE_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


@pytest.mark.parametrize(
    ("case_name", "rel_path", "secret_payload"),
    [
        (
            "private-key-pem",
            "keys/id_rsa",
            "-----BEGIN OPENSSH PRIVATE KEY-----\nfake-key-material\n-----END OPENSSH PRIVATE KEY-----\n",
        ),
        (
            "github-pat",
            "config/token.txt",
            "ghp_1234567890abcdefghijklmnopqrstuvwx\n",
        ),
        (
            "aws-access-key",
            "config/aws.env",
            "AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n",
        ),
    ],
)
def test_bundle_script_blocks_export_on_tracked_secret(
    tmp_path: Path,
    case_name: str,
    rel_path: str,
    secret_payload: str,
):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / f"repo-{case_name}"
    out_root = tmp_path / f"exports-{case_name}"
    _init_repo_with_file(repo_dir, rel_path, secret_payload)

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode != 0, f"Expected export to fail for {case_name}"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Offline secret scan blocked bundle export" in combined
    created_dirs = list(out_root.iterdir()) if out_root.exists() else []
    assert created_dirs == [], f"Expected no bundle export dir on block, got: {created_dirs}"


def test_bundle_script_allows_clean_repo_export(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-clean"
    out_root = tmp_path / "exports-clean"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected clean export to pass, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    export_dir = created_dirs[0]
    assert (export_dir / "MANIFEST.sha256").is_file()
    if (export_dir / "PROVENANCE.json").exists():
        assert (export_dir / "PROVENANCE.json").stat().st_size > 0


def test_bundle_script_ignores_untracked_ignored_files(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-ignored"
    out_root = tmp_path / "exports-ignored"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    gitignore = repo_dir / ".gitignore"
    gitignore.write_text(".env.local\nsecrets/\n", encoding="utf-8")
    subprocess.run(["git", "add", ".gitignore"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add gitignore"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )

    (repo_dir / ".env.local").write_text("AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n", encoding="utf-8")
    ignored_key = repo_dir / "secrets" / "local_key.pem"
    ignored_key.parent.mkdir(parents=True, exist_ok=True)
    ignored_key.write_text(
        "-----BEGIN OPENSSH PRIVATE KEY-----\nlocal-only\n-----END OPENSSH PRIVATE KEY-----\n",
        encoding="utf-8",
    )

    check_ignore = subprocess.run(
        ["git", "check-ignore", "--quiet", ".env.local", "secrets/local_key.pem"],
        cwd=repo_dir,
        capture_output=True,
    )
    assert check_ignore.returncode == 0, "Expected fixture files to be git-ignored"

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected export to pass despite ignored files, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()
3test@example.invalidfrom __future__ import annotations

import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
BUNDLE_SCRIPT = REPO_ROOT / "scripts" / "bundle_and_mirror.sh"


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim so signing/verification never needs a keyring."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        'out=""\n'
        'sig=""\n'
        'data=""\n'
        'mode=""\n'
        "while [[ $# -gt 0 ]]; do\n"
        '  case "$1" in\n'
        '    --detach-sign) mode="sign"; shift ;;\n'
        '    --verify) mode="verify"; shift; sig="${1:-}"; data="${2:-}"; break ;;\n'
        '    --output) shift; out="${1:-}"; shift ;;\n'
        "    *) shift ;;\n'
        "  esac\n"
        "done\n"
        'if [[ "$mode" == "sign" ]]; then\n'
        '  [[ -n "$out" ]] || exit 1\n'
        '  printf "VALID-OFFLINE-GPG-SIG\\n" > "$out"\n'
        "  exit 0\n"
        "fi\n"
        'if [[ "$mode" == "verify" ]]; then\n'
        '  [[ -n "$sig" && -f "$sig" ]] || exit 1\n'
        '  [[ -n "$data" && -f "$data" ]] || exit 1\n'
        '  grep -q "^VALID-OFFLINE-GPG-SIG$" "$sig"\n'
        "  exit 0\n"
        "fi\n"
        "exit 1\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _init_repo_with_file(repo_dir: Path, rel_name: str, content: str) -> None:
    repo_dir.mkdir(parents=True, exist_ok=True)
    subprocess.run(["git", "init", "-b", "main"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "config", "user.email", "test@example.invalid"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    subprocess.run(
        ["git", "config", "user.name", "Vault Test"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    target = repo_dir / rel_name
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(content, encoding="utf-8")
    subprocess.run(["git", "add", rel_name], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add fixture file"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )


def _run_bundle_script(
    source_repo: Path,
    out_root: Path,
    fake_bin: Path,
    scan_mode: str = "strict",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    env["SOURCE_REPO"] = str(source_repo)
    env["REPO_NAME"] = "adpbetty-one-way-vault"
    env["OUT_ROOT"] = str(out_root)
    env["SIGN_MODE"] = "gpg"
    env["SECRET_SCAN_MODE"] = scan_mode
    env["SECRET_SCAN_ENGINE"] = "builtin"
    env["REQUIRE_EXTERNAL_SCANNER"] = "0"
    env["DRY_RUN"] = "1"
    return subprocess.run(
        ["bash", str(BUNDLE_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


@pytest.mark.parametrize(
    ("case_name", "rel_path", "secret_payload"),
    [
        (
            "private-key-pem",
            "keys/id_rsa",
            "-----BEGIN OPENSSH PRIVATE KEY-----\nfake-key-material\n-----END OPENSSH PRIVATE KEY-----\n",
        ),
        (
            "github-pat",
            "config/token.txt",
            "ghp_1234567890abcdefghijklmnopqrstuvwx\n",
        ),
        (
            "aws-access-key",
            "config/aws.env",
            "AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n",
        ),
    ],
)
def test_bundle_script_blocks_export_on_tracked_secret(
    tmp_path: Path,
    case_name: str,
    rel_path: str,
    secret_payload: str,
):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / f"repo-{case_name}"
    out_root = tmp_path / f"exports-{case_name}"
    _init_repo_with_file(repo_dir, rel_path, secret_payload)

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode != 0, f"Expected export to fail for {case_name}"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Offline secret scan blocked bundle export" in combined
    created_dirs = list(out_root.iterdir()) if out_root.exists() else []
    assert created_dirs == [], f"Expected no bundle export dir on block, got: {created_dirs}"


def test_bundle_script_allows_clean_repo_export(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-clean"
    out_root = tmp_path / "exports-clean"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected clean export to pass, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()


def test_bundle_script_ignores_untracked_ignored_files(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-ignored"
    out_root = tmp_path / "exports-ignored"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    gitignore = repo_dir / ".gitignore"
    gitignore.write_text(".env.local\nsecrets/\n", encoding="utf-8")
    subprocess.run(["git", "add", ".gitignore"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add gitignore"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )

    (repo_dir / ".env.local").write_text("AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n", encoding="utf-8")
    ignored_key = repo_dir / "secrets" / "local_key.pem"
    ignored_key.parent.mkdir(parents=True, exist_ok=True)
    ignored_key.write_text(
        "-----BEGIN OPENSSH PRIVATE KEY-----\nlocal-only\n-----END OPENSSH PRIVATE KEY-----\n",
        encoding="utf-8",
    )

    check_ignore = subprocess.run(
        ["git", "check-ignore", "--quiet", ".env.local", "secrets/local_key.pem"],
        cwd=repo_dir,
        capture_output=True,
    )
    assert check_ignore.returncode == 0, "Expected fixture files to be git-ignored"

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected export to pass despite ignored files, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()
# AI Safety, Provenance, and Lawful Defense Policy

1. **Scope & Ownership:** Controls apply strictly to owned/authorized repositories, accounts, datasets, and media assets. Unauthorized probing, interference, or external retaliation is prohibited.
2. **Data Minimization:** Never transmit secrets, credentials, private records, or unreleased client/studio files into external AI tools.
3. **Provenance & Integrity:** All distributable archives and bundles require SHA-256 manifests, verified signatures (GPG or SSHSIG), and pass/fail verification logs prior to publication.
4. **Least Privilege:** Default CI permissions are read-only (`contents: read`); mirroring and exports default to dry-run/safe modes and allowlisted destinations.
5. **Licensing & Attribution:** Code artifacts declare explicit licenses (e.g., MIT/Apache-2.0 dual license); creative works carry explicit terms and takedown/dispute records.
6. **Incident Response:** On suspected compromise, revoke credentials, preserve read-only evidence snapshots, rotate keys, and notify affected parties or counsel as required by law.
# AI Safety, Provenance, and Lawful Defense Policy

1. **Scope & Ownership:** Controls apply strictly to owned/authorized repositories, accounts, datasets, and media assets. Unauthorized probing, interference, or external retaliation is prohibited.
2. **Data Minimization:** Never transmit secrets, credentials, private records, or unreleased client/studio files into external AI tools.
3. **Provenance & Integrity:** All distributable archives and bundles require SHA-256 manifests, verified signatures (GPG or SSHSIG), and pass/fail verification logs prior to publication.
4. **Least Privilege:** Default CI permissions are read-only (`contents: read`); mirroring and exports default to dry-run/safe modes and allowlisted destinations.
5. **Licensing & Attribution:** Code artifacts declare explicit licenses (e.g., MIT/Apache-2.0 dual license); creative works carry explicit terms and takedown/dispute records.
6. **Incident Response:** On suspected compromise, revoke credentials, preserve read-only evidence snapshots, rotate keys, and notify affected parties or counsel as required by law.
0123456789PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_workflow_ordering.py
Draft a shell script that creates a signed git bundle with a SHA-256 manifest and verifies it before importing into my owned GitHub mirror repositories.
#!/usr/bin/env bash
# Create, sign, hash-manifest, verify, and mirror a Git bundle
# strictly to owned GitHub accounts (re1Lucky365, adpsnake7-beep, adpbetty).
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
SIG_FILE="${BUNDLE_FILE}.asc"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"

# Optional GPG key fingerprint (leave empty to use default signing key)
GPG_KEY_ID="${GPG_KEY_ID:-}"

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Override via env, e.g.:
#   MIRROR_TARGETS="git@github.com:re1Lucky365/my-repo.git git@github.com:adpbetty/my-repo.git"
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"   # 1 = verify only, 0 = actually push to mirrors

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }

require_cmd() {
    command -v "$1" >/dev/null 2>&1 || die "Required command not found: $1"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        if [[ "$owner" == "$allowed" ]]; then
            return 0
        fi
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

# --- Preflight ---
require_cmd git
require_cmd gpg
require_cmd sha256sum

[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. GPG-Sign the Bundle ---
info "Signing bundle with GPG"
GPG_ARGS=(--armor --detach-sign --output "$SIG_FILE")
if [[ -n "$GPG_KEY_ID" ]]; then
    GPG_ARGS+=(--local-user "$GPG_KEY_ID")
fi
gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"

# --- 3. Write Read-Only MANIFEST.sha256 ---
info "Generating MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum "$(basename "$BUNDLE_FILE")" "$(basename "$SIG_FILE")" > "$(basename "$MANIFEST_FILE")"
)

chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

info "Verifying GPG detached signature"
gpg --verify "$SIG_FILE" "$BUNDLE_FILE"

info "Verifying Git bundle integrity and prerequisites"
git -C "$SOURCE_REPO" bundle verify "$BUNDLE_FILE"

info "Bundle sealed and verified at: $BUNDLE_DIR"

# --- 5. Import into Owned GitHub Mirrors ---
if [[ -z "$MIRROR_TARGETS" ]]; then
    info "No MIRROR_TARGETS set; skipping mirror import."
    exit 0
fi

# Validate every target against the allowlist before pushing any
read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] Would push verified bundle to: $target"
    else
        info "Pushing verified bundle to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    fi
done

info "Done."
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
git@github.com
mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Yes everything 
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Let's find all and fix everything and make it better and more powerful and sophisticated and secure and clean and honest and fair and just and lawful and equal and lawful and safe and secure and protected legally worldwide for all
# 1. Offline pytest suite (workflow ordering, master pipeline, quarantine bundle)
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py

# 2. Create, sign, hash, and verify bundle locally
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh

# 3. Dry run against owned GitHub accounts
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh

# 4. Push only after dry run passes
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh
#!/usr/bin/env bash
# Hardened Git bundle export, signing (GPG or SSHSIG), SHA-256 sealing,
# verification, and allowlisted mirroring for owned accounts:
#   re1Lucky365, adpsnake7-beep, adpbetty
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

# Signing mode: "gpg" (default) or "ssh" (SSHSIG via ssh-keygen)
SIGN_MODE="${SIGN_MODE:-gpg}"
GPG_KEY_ID="${GPG_KEY_ID:-}"
SSH_SIGNING_KEY="${SSH_SIGNING_KEY:-}"          # Path to private key for signing
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"  # Path to allowed_signers for verify
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"

case "$SIGN_MODE" in
    gpg) SIG_FILE="${BUNDLE_FILE}.asc" ;;
    ssh) SIG_FILE="${BUNDLE_FILE}.sig" ;;
    *)   echo "ERROR: Unsupported SIGN_MODE: $SIGN_MODE" >&2; exit 1 ;;
esac

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Space-separated GitHub SSH or HTTPS .git URLs belonging to ALLOWED_OWNERS
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"         # 1 = verify only, 0 = push
PUSH_MODE="${PUSH_MODE:-safe}"    # "safe" (branches + tags) or "mirror" (destructive full mirror)

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        [[ "$owner" == "$allowed" ]] && return 0
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

json_escape() {
    local s="$1"
    s="${s//\\/\\\\}"
    s="${s//\"/\\\"}"
    printf '%s' "$s"
}

# --- Preflight ---
require_cmd git
require_cmd sha256sum
[[ "$SIGN_MODE" == "gpg" ]] && require_cmd gpg
[[ "$SIGN_MODE" == "ssh" ]] && require_cmd ssh-keygen

reject_symlink "$SOURCE_REPO"
reject_symlink "$OUT_ROOT"
[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle (--all) from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. Sign Bundle ---
if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Signing bundle with GPG (detached ASCII armor)"
    GPG_ARGS=(--batch --yes --armor --detach-sign --output "$SIG_FILE")
    [[ -n "$GPG_KEY_ID" ]] && GPG_ARGS+=(--local-user "$GPG_KEY_ID")
    gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"
else
    [[ -n "$SSH_SIGNING_KEY" ]] || die "SSH_SIGNING_KEY is required when SIGN_MODE=ssh"
    info "Signing bundle with SSHSIG"
    ssh-keygen -Y sign -n "$SSH_NAMESPACE" -f "$SSH_SIGNING_KEY" "$BUNDLE_FILE"
    [[ -f "${BUNDLE_FILE}.sig" ]] || die "Expected SSH signature ${BUNDLE_FILE}.sig"
fi

# --- 3. Compute Digests & Write Provenance + Manifest ---
BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print $1}')"
SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print $1}')"

cat > "$PROVENANCE_FILE" <<EOF
{
  "schema": "adpbetty.bundle.provenance/v1",
  "created_utc": "$(json_escape "$TIMESTAMP")",
  "repo_name": "$(json_escape "$REPO_NAME")",
  "license_spdx": "MIT OR Apache-2.0",
  "sign_mode": "$(json_escape "$SIGN_MODE")",
  "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "bundle_file": "$(json_escape "$(basename "$BUNDLE_FILE")")",
  "bundle_sha256": "$BUNDLE_SHA",
  "signature_file": "$(json_escape "$(basename "$SIG_FILE")")",
  "signature_sha256": "$SIG_SHA"
}
EOF

(
    cd "$BUNDLE_DIR"
    sha256sum \
        "$(basename "$BUNDLE_FILE")" \
        "$(basename "$SIG_FILE")" \
        "$(basename "$PROVENANCE_FILE")" \
        > "$(basename "$MANIFEST_FILE")"
)

# Lock artifacts read-only (0440) and directory (0550)
chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$PROVENANCE_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Verifying GPG detached signature"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
else
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required to verify SIGN_MODE=ssh"
    info "Verifying SSHSIG signature"
    ssh-keygen -Y verify -f "$SSH_ALLOWED_SIGNERS" -I "*" -n "$SSH_NAMESPACE" -s "$SIG_FILE" < "$BUNDLE_FILE"
fi

info "Verifying Git bundle integrity"
git bundle verify "$BUNDLE_FILE"

info "Sealed and verified bundle at: $BUNDLE_DIR"

# --- 5. Import into Allowlisted Owned Mirrors ---
[[ -n "$MIRROR_TARGETS" ]] || { info "No MIRROR_TARGETS set; stopping after verification."; exit 0; }

read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] (PUSH_MODE=${PUSH_MODE}) Would push verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" show-ref --heads --tags | head -n 20
    elif [[ "$PUSH_MODE" == "mirror" ]]; then
        info "Mirroring (destructive) verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    else
        info "Pushing branches and tags to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --prune "$target" 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
    fi
done

info "Mirror workflow complete."
#!/usr/bin/env bash
# Standalone offline verifier for sealed Git bundle export directories.
# Validates MANIFEST.sha256, PROVENANCE.json, GPG or SSHSIG signatures,
# and git bundle integrity without touching any remote.
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

BUNDLE_DIR="${1:-}"
[[ -n "$BUNDLE_DIR" ]] || {
    echo "Usage: $0 <bundle-export-dir>" >&2
    exit 2
}

# Optional verification overrides
SIGN_MODE="${SIGN_MODE:-}"                        # auto | gpg | ssh
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"
SSH_REVOCATION_LIST="${SSH_REVOCATION_LIST:-}"
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"
SSH_PRINCIPAL="${SSH_PRINCIPAL:-*}"
EXPECTED_LICENSE="${EXPECTED_LICENSE:-MIT OR Apache-2.0}"
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

die() { echo "FAIL: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

require_cmd sha256sum
require_cmd git
require_cmd python3

reject_symlink "$BUNDLE_DIR"
[[ -d "$BUNDLE_DIR" ]] || die "Bundle directory does not exist: $BUNDLE_DIR"

MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

for req in "$MANIFEST_FILE" "$PROVENANCE_FILE"; do
    reject_symlink "$req"
    [[ -f "$req" ]] || die "Missing required artifact: $req"
done

# --- 1. Parse & Validate PROVENANCE.json ---
info "Validating PROVENANCE.json schema and ownership metadata"
PROVENANCE_META="$(
    python3 - "$PROVENANCE_FILE" "$EXPECTED_LICENSE" "${ALLOWED_OWNERS[@]}" <<'PY'
import json
import sys

prov_path, expected_license, *allowed_owners = sys.argv[1:]
allowed_set = set(allowed_owners)

with open(prov_path, "r", encoding="utf-8") as f:
    data = json.load(f)

if not isinstance(data, dict):
    raise SystemExit("PROVENANCE.json must be a JSON object")

if data.get("schema") != "adpbetty.bundle.provenance/v1":
    raise SystemExit(f"Unexpected provenance schema: {data.get('schema')!r}")

if data.get("license_spdx") != expected_license:
    raise SystemExit(
        f"License mismatch: expected {expected_license!r}, got {data.get('license_spdx')!r}"
    )

sign_mode = data.get("sign_mode")
if sign_mode not in ("gpg", "ssh"):
    raise SystemExit(f"Invalid sign_mode in PROVENANCE.json: {sign_mode!r}")

owners = data.get("allowed_owners")
if not isinstance(owners, list) or not owners or not all(isinstance(o, str) for o in owners):
    raise SystemExit("allowed_owners must be a non-empty list of strings")

outside = sorted(set(owners) - allowed_set)
if outside:
    raise SystemExit(f"Provenance lists owners outside allowlist: {outside}")

for key in ("bundle_file", "bundle_sha256", "signature_file", "signature_sha256"):
    val = data.get(key)
    if not isinstance(val, str) or not val or "/" in val or "\\" in val:
        raise SystemExit(f"Invalid or unsafe filename/digest in {key}: {val!r}")

print(
    "\t".join([
        sign_mode,
        data["bundle_file"],
        data["bundle_sha256"].lower(),
        data["signature_file"],
        data["signature_sha256"].lower(),
    ])
)
PY
)"

IFS=$'\t' read -r PROV_SIGN_MODE BUNDLE_NAME PROV_BUNDLE_SHA SIG_NAME PROV_SIG_SHA <<< "$PROVENANCE_META"

MODE="${SIGN_MODE:-$PROV_SIGN_MODE}"
[[ "$MODE" == "$PROV_SIGN_MODE" ]] || die "SIGN_MODE ($MODE) disagrees with PROVENANCE.json ($PROV_SIGN_MODE)"

BUNDLE_FILE="${BUNDLE_DIR}/${BUNDLE_NAME}"
SIG_FILE="${BUNDLE_DIR}/${SIG_NAME}"
PROV_NAME="$(basename "$PROVENANCE_FILE")"

for art in "$BUNDLE_FILE" "$SIG_FILE"; do
    reject_symlink "$art"
    [[ -f "$art" ]] || die "Missing referenced artifact: $art"
done

# --- 2. Verify MANIFEST.sha256 Covers All Artifacts ---
info "Verifying MANIFEST.sha256 coverage and checksums"
python3 - "$MANIFEST_FILE" "$BUNDLE_NAME" "$SIG_NAME" "$PROV_NAME" <<'PY'
import sys

manifest_path, *required = sys.argv[1:]
seen = set()

with open(manifest_path, "r", encoding="utf-8") as f:
    for line in f:
        line = line.rstrip("\r\n")
        if not line:
            continue
        parts = line.split("  ", 1)
        if len(parts) != 2:
            parts = line.split(" *", 1)
        if len(parts) != 2:
            raise SystemExit(f"Malformed manifest line: {line!r}")
        digest, fname = parts
        if len(digest) != 64 or any(c not in "0123456789abcdefABCDEF" for c in digest):
            raise SystemExit(f"Invalid SHA-256 digest for {fname}: {digest}")
        seen.add(fname)

missing = [name for name in required if name not in seen]
if missing:
    raise SystemExit(f"MANIFEST.sha256 missing required entries: {missing}")
PY

(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "MANIFEST.sha256"
)

# --- 3. Cross-Check PROVENANCE.json Digests Against Actual Files ---
info "Cross-checking PROVENANCE.json digests"
ACTUAL_BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print tolower($1)}')"
ACTUAL_SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print tolower($1)}')"

[[ "$ACTUAL_BUNDLE_SHA" == "$PROV_BUNDLE_SHA" ]] \
    || die "Bundle SHA-256 mismatch (provenance=${PROV_BUNDLE_SHA}, actual=${ACTUAL_BUNDLE_SHA})"
[[ "$ACTUAL_SIG_SHA" == "$PROV_SIG_SHA" ]] \
    || die "Signature SHA-256 mismatch (provenance=${PROV_SIG_SHA}, actual=${ACTUAL_SIG_SHA})"

# --- 4. Verify Cryptographic Signature (GPG or SSHSIG) ---
if [[ "$MODE" == "gpg" ]]; then
    require_cmd gpg
    info "Verifying GPG detached signature: $SIG_NAME"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
elif [[ "$MODE" == "ssh" ]]; then
    require_cmd ssh-keygen
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required for SSHSIG verification"
    reject_symlink "$SSH_ALLOWED_SIGNERS"
    [[ -f "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS not found: $SSH_ALLOWED_SIGNERS"

    SSH_ARGS=(-Y verify -f "$SSH_ALLOWED_SIGNERS" -I "$SSH_PRINCIPAL" -n "$SSH_NAMESPACE" -s "$SIG_FILE")
    if [[ -n "$SSH_REVOCATION_LIST" ]]; then
        reject_symlink "$SSH_REVOCATION_LIST"
        [[ -f "$SSH_REVOCATION_LIST" ]] || die "SSH_REVOCATION_LIST not found: $SSH_REVOCATION_LIST"
        SSH_ARGS+=(-r "$SSH_REVOCATION_LIST")
    fi

    info "Verifying SSHSIG signature: $SIG_NAME"
    ssh-keygen "${SSH_ARGS[@]}" < "$BUNDLE_FILE"
else
    die "Unsupported verification mode: $MODE"
fi

# --- 5. Verify Git Bundle Integrity ---
info "Verifying Git bundle integrity: $0123456789PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_workflow_ordering.py
Draft a shell script that creates a signed git bundle with a SHA-256 manifest and verifies it before importing into my owned GitHub mirror repositories.
#!/usr/bin/env bash
# Create, sign, hash-manifest, verify, and mirror a Git bundle
# strictly to owned GitHub accounts (re1Lucky365, adpsnake7-beep, adpbetty).
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
SIG_FILE="${BUNDLE_FILE}.asc"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"

# Optional GPG key fingerprint (leave empty to use default signing key)
GPG_KEY_ID="${GPG_KEY_ID:-}"

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Override via env, e.g.:
#   MIRROR_TARGETS="git@github.com:re1Lucky365/my-repo.git git@github.com:adpbetty/my-repo.git"
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"   # 1 = verify only, 0 = actually push to mirrors

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }

require_cmd() {
    command -v "$1" >/dev/null 2>&1 || die "Required command not found: $1"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        if [[ "$owner" == "$allowed" ]]; then
            return 0
        fi
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

# --- Preflight ---
require_cmd git
require_cmd gpg
require_cmd sha256sum

[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. GPG-Sign the Bundle ---
info "Signing bundle with GPG"
GPG_ARGS=(--armor --detach-sign --output "$SIG_FILE")
if [[ -n "$GPG_KEY_ID" ]]; then
    GPG_ARGS+=(--local-user "$GPG_KEY_ID")
fi
gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"

# --- 3. Write Read-Only MANIFEST.sha256 ---
info "Generating MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum "$(basename "$BUNDLE_FILE")" "$(basename "$SIG_FILE")" > "$(basename "$MANIFEST_FILE")"
)

chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

info "Verifying GPG detached signature"
gpg --verify "$SIG_FILE" "$BUNDLE_FILE"

info "Verifying Git bundle integrity and prerequisites"
git -C "$SOURCE_REPO" bundle verify "$BUNDLE_FILE"

info "Bundle sealed and verified at: $BUNDLE_DIR"

# --- 5. Import into Owned GitHub Mirrors ---
if [[ -z "$MIRROR_TARGETS" ]]; then
    info "No MIRROR_TARGETS set; skipping mirror import."
    exit 0
fi

# Validate every target against the allowlist before pushing any
read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] Would push verified bundle to: $target"
    else
        info "Pushing verified bundle to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    fi
done

info "Done."
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
git@github.com
mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Yes everything 
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Let's find all and fix everything and make it better and more powerful and sophisticated and secure and clean and honest and fair and just and lawful and equal and lawful and safe and secure and protected legally worldwide for all
# 1. Offline pytest suite (workflow ordering, master pipeline, quarantine bundle)
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py

# 2. Create, sign, hash, and verify bundle locally
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh

# 3. Dry run against owned GitHub accounts
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh

# 4. Push only after dry run passes
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh
#!/usr/bin/env bash
# Hardened Git bundle export, signing (GPG or SSHSIG), SHA-256 sealing,
# verification, and allowlisted mirroring for owned accounts:
#   re1Lucky365, adpsnake7-beep, adpbetty
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

# Signing mode: "gpg" (default) or "ssh" (SSHSIG via ssh-keygen)
SIGN_MODE="${SIGN_MODE:-gpg}"
GPG_KEY_ID="${GPG_KEY_ID:-}"
SSH_SIGNING_KEY="${SSH_SIGNING_KEY:-}"          # Path to private key for signing
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"  # Path to allowed_signers for verify
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"

case "$SIGN_MODE" in
    gpg) SIG_FILE="${BUNDLE_FILE}.asc" ;;
    ssh) SIG_FILE="${BUNDLE_FILE}.sig" ;;
    *)   echo "ERROR: Unsupported SIGN_MODE: $SIGN_MODE" >&2; exit 1 ;;
esac

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Space-separated GitHub SSH or HTTPS .git URLs belonging to ALLOWED_OWNERS
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"         # 1 = verify only, 0 = push
PUSH_MODE="${PUSH_MODE:-safe}"    # "safe" (branches + tags) or "mirror" (destructive full mirror)

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        [[ "$owner" == "$allowed" ]] && return 0
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

json_escape() {
    local s="$1"
    s="${s//\\/\\\\}"
    s="${s//\"/\\\"}"
    printf '%s' "$s"
}

# --- Preflight ---
require_cmd git
require_cmd sha256sum
[[ "$SIGN_MODE" == "gpg" ]] && require_cmd gpg
[[ "$SIGN_MODE" == "ssh" ]] && require_cmd ssh-keygen

reject_symlink "$SOURCE_REPO"
reject_symlink "$OUT_ROOT"
[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle (--all) from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. Sign Bundle ---
if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Signing bundle with GPG (detached ASCII armor)"
    GPG_ARGS=(--batch --yes --armor --detach-sign --output "$SIG_FILE")
    [[ -n "$GPG_KEY_ID" ]] && GPG_ARGS+=(--local-user "$GPG_KEY_ID")
    gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"
else
    [[ -n "$SSH_SIGNING_KEY" ]] || die "SSH_SIGNING_KEY is required when SIGN_MODE=ssh"
    info "Signing bundle with SSHSIG"
    ssh-keygen -Y sign -n "$SSH_NAMESPACE" -f "$SSH_SIGNING_KEY" "$BUNDLE_FILE"
    [[ -f "${BUNDLE_FILE}.sig" ]] || die "Expected SSH signature ${BUNDLE_FILE}.sig"
fi

# --- 3. Compute Digests & Write Provenance + Manifest ---
BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print $1}')"
SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print $1}')"

cat > "$PROVENANCE_FILE" <<EOF
{
  "schema": "adpbetty.bundle.provenance/v1",
  "created_utc": "$(json_escape "$TIMESTAMP")",
  "repo_name": "$(json_escape "$REPO_NAME")",
  "license_spdx": "MIT OR Apache-2.0",
  "sign_mode": "$(json_escape "$SIGN_MODE")",
  "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "bundle_file": "$(json_escape "$(basename "$BUNDLE_FILE")")",
  "bundle_sha256": "$BUNDLE_SHA",
  "signature_file": "$(json_escape "$(basename "$SIG_FILE")")",
  "signature_sha256": "$SIG_SHA"
}
EOF

(
    cd "$BUNDLE_DIR"
    sha256sum \
        "$(basename "$BUNDLE_FILE")" \
        "$(basename "$SIG_FILE")" \
        "$(basename "$PROVENANCE_FILE")" \
        > "$(basename "$MANIFEST_FILE")"
)

# Lock artifacts read-only (0440) and directory (0550)
chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$PROVENANCE_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Verifying GPG detached signature"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
else
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required to verify SIGN_MODE=ssh"
    info "Verifying SSHSIG signature"
    ssh-keygen -Y verify -f "$SSH_ALLOWED_SIGNERS" -I "*" -n "$SSH_NAMESPACE" -s "$SIG_FILE" < "$BUNDLE_FILE"
fi

info "Verifying Git bundle integrity"
git bundle verify "$BUNDLE_FILE"

info "Sealed and verified bundle at: $BUNDLE_DIR"

# --- 5. Import into Allowlisted Owned Mirrors ---
[[ -n "$MIRROR_TARGETS" ]] || { info "No MIRROR_TARGETS set; stopping after verification."; exit 0; }

read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] (PUSH_MODE=${PUSH_MODE}) Would push verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" show-ref --heads --tags | head -n 20
    elif [[ "$PUSH_MODE" == "mirror" ]]; then
        info "Mirroring (destructive) verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    else
        info "Pushing branches and tags to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --prune "$target" 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
    fi
done

info "Mirror workflow complete."
#!/usr/bin/env bash
# Standalone offline verifier for sealed Git bundle export directories.
# Validates MANIFEST.sha256, PROVENANCE.json, GPG or SSHSIG signatures,
# and git bundle integrity without touching any remote.
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

BUNDLE_DIR="${1:-}"
[[ -n "$BUNDLE_DIR" ]] || {
    echo "Usage: $0 <bundle-export-dir>" >&2
    exit 2
}

# Optional verification overrides
SIGN_MODE="${SIGN_MODE:-}"                        # auto | gpg | ssh
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"
SSH_REVOCATION_LIST="${SSH_REVOCATION_LIST:-}"
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"
SSH_PRINCIPAL="${SSH_PRINCIPAL:-*}"
EXPECTED_LICENSE="${EXPECTED_LICENSE:-MIT OR Apache-2.0}"
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

die() { echo "FAIL: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

require_cmd sha256sum
require_cmd git
require_cmd python3

reject_symlink "$BUNDLE_DIR"
[[ -d "$BUNDLE_DIR" ]] || die "Bundle directory does not exist: $BUNDLE_DIR"

MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

for req in "$MANIFEST_FILE" "$PROVENANCE_FILE"; do
    reject_symlink "$req"
    [[ -f "$req" ]] || die "Missing required artifact: $req"
done

# --- 1. Parse & Validate PROVENANCE.json ---
info "Validating PROVENANCE.json schema and ownership metadata"
PROVENANCE_META="$(
    python3 - "$PROVENANCE_FILE" "$EXPECTED_LICENSE" "${ALLOWED_OWNERS[@]}" <<'PY'
import json
import sys

prov_path, expected_license, *allowed_owners = sys.argv[1:]
allowed_set = set(allowed_owners)

with open(prov_path, "r", encoding="utf-8") as f:
    data = json.load(f)

if not isinstance(data, dict):
    raise SystemExit("PROVENANCE.json must be a JSON object")

if data.get("schema") != "adpbetty.bundle.provenance/v1":
    raise SystemExit(f"Unexpected provenance schema: {data.get('schema')!r}")

if data.get("license_spdx") != expected_license:
    raise SystemExit(
        f"License mismatch: expected {expected_license!r}, got {data.get('license_spdx')!r}"
    )

sign_mode = data.get("sign_mode")
if sign_mode not in ("gpg", "ssh"):
    raise SystemExit(f"Invalid sign_mode in PROVENANCE.json: {sign_mode!r}")

owners = data.get("allowed_owners")
if not isinstance(owners, list) or not owners or not all(isinstance(o, str) for o in owners):
    raise SystemExit("allowed_owners must be a non-empty list of strings")

outside = sorted(set(owners) - allowed_set)
if outside:
    raise SystemExit(f"Provenance lists owners outside allowlist: {outside}")

for key in ("bundle_file", "bundle_sha256", "signature_file", "signature_sha256"):
    val = data.get(key)
    if not isinstance(val, str) or not val or "/" in val or "\\" in val:
        raise SystemExit(f"Invalid or unsafe filename/digest in {key}: {val!r}")

print(
    "\t".join([
        sign_mode,
        data["bundle_file"],
        data["bundle_sha256"].lower(),
        data["signature_file"],
        data["signature_sha256"].lower(),
    ])
)
PY
)"

IFS=$'\t' read -r PROV_SIGN_MODE BUNDLE_NAME PROV_BUNDLE_SHA SIG_NAME PROV_SIG_SHA <<< "$PROVENANCE_META"

MODE="${SIGN_MODE:-$PROV_SIGN_MODE}"
[[ "$MODE" == "$PROV_SIGN_MODE" ]] || die "SIGN_MODE ($MODE) disagrees with PROVENANCE.json ($PROV_SIGN_MODE)"

BUNDLE_FILE="${BUNDLE_DIR}/${BUNDLE_NAME}"
SIG_FILE="${BUNDLE_DIR}/${SIG_NAME}"
PROV_NAME="$(basename "$PROVENANCE_FILE")"

for art in "$BUNDLE_FILE" "$SIG_FILE"; do
    reject_symlink "$art"
    [[ -f "$art" ]] || die "Missing referenced artifact: $art"
done

# --- 2. Verify MANIFEST.sha256 Covers All Artifacts ---
info "Verifying MANIFEST.sha256 coverage and checksums"
python3 - "$MANIFEST_FILE" "$BUNDLE_NAME" "$SIG_NAME" "$PROV_NAME" <<'PY'
import sys

manifest_path, *required = sys.argv[1:]
seen = set()

with open(manifest_path, "r", encoding="utf-8") as f:
    for line in f:
        line = line.rstrip("\r\n")
        if not line:
            continue
        parts = line.split("  ", 1)
        if len(parts) != 2:
            parts = line.split(" *", 1)
        if len(parts) != 2:
            raise SystemExit(f"Malformed manifest line: {line!r}")
        digest, fname = parts
        if len(digest) != 64 or any(c not in "0123456789abcdefABCDEF" for c in digest):
            raise SystemExit(f"Invalid SHA-256 digest for {fname}: {digest}")
        seen.add(fname)

missing = [name for name in required if name not in seen]
if missing:
    raise SystemExit(f"MANIFEST.sha256 missing required entries: {missing}")
PY

(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "MANIFEST.sha256"
)

# --- 3. Cross-Check PROVENANCE.json Digests Against Actual Files ---
info "Cross-checking PROVENANCE.json digests"
ACTUAL_BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print tolower($1)}')"
ACTUAL_SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print tolower($1)}')"

[[ "$ACTUAL_BUNDLE_SHA" == "$PROV_BUNDLE_SHA" ]] \
    || die "Bundle SHA-256 mismatch (provenance=${PROV_BUNDLE_SHA}, actual=${ACTUAL_BUNDLE_SHA})"
[[ "$ACTUAL_SIG_SHA" == "$PROV_SIG_SHA" ]] \
    || die "Signature SHA-256 mismatch (provenance=${PROV_SIG_SHA}, actual=${ACTUAL_SIG_SHA})"

# --- 4. Verify Cryptographic Signature (GPG or SSHSIG) ---
if [[ "$MODE" == "gpg" ]]; then
    require_cmd gpg
    info "Verifying GPG detached signature: $SIG_NAME"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
elif [[ "$MODE" == "ssh" ]]; then
    require_cmd ssh-keygen
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required for SSHSIG verification"
    reject_symlink "$SSH_ALLOWED_SIGNERS"
    [[ -f "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS not found: $SSH_ALLOWED_SIGNERS"

    SSH_ARGS=(-Y verify -f "$SSH_ALLOWED_SIGNERS" -I "$SSH_PRINCIPAL" -n "$SSH_NAMESPACE" -s "$SIG_FILE")
    if [[ -n "$SSH_REVOCATION_LIST" ]]; then
        reject_symlink "$SSH_REVOCATION_LIST"
        [[ -f "$SSH_REVOCATION_LIST" ]] || die "SSH_REVOCATION_LIST not found: $SSH_REVOCATION_LIST"
        SSH_ARGS+=(-r "$SSH_REVOCATION_LIST")
    fi

    info "Verifying SSHSIG signature: $SIG_NAME"
    ssh-keygen "${SSH_ARGS[@]}" < "$BUNDLE_FILE"
else
    die "Unsupported verification mode: $MODE"
fi

# --- 5. Verify Git Bundle Integrity ---
info "Verifying Git bundle integrity: $0027# AI Safety, Provenance, and Lawful Defense Policy

1. **Scope & Ownership:** Controls apply strictly to owned/authorized repositories, accounts, datasets, and media assets. Unauthorized probing, interference, or external retaliation is prohibited.
2. **Data Minimization:** Never transmit secrets, credentials, private records, or unreleased client/studio files into external AI tools.
3. **Provenance & Integrity:** All distributable archives and bundles require SHA-256 manifests, verified signatures (GPG or SSHSIG), and pass/fail verification logs prior to publication.
4. **Least Privilege:** Default CI permissions are read-only (`contents: read`); mirroring and exports default to dry-run/safe modes and allowlisted destinations.
5. **Licensing & Attribution:** Code artifacts declare explicit licenses (e.g., MIT/Apache-2.0 dual license); creative works carry explicit terms and takedown/dispute records.
6. **Incident Response:** On suspected compromise, revoke credentials, preserve read-only evidence snapshots, rotate keys, and notify affected parties or counsel as required by law.
0027# AI Safety, Provenance, and Lawful Defense Policy

1. **Scope & Ownership:** Controls apply strictly to owned/authorized repositories, accounts, datasets, and media assets. Unauthorized probing, interference, or external retaliation is prohibited.
2. **Data Minimization:** Never transmit secrets, credentials, private records, or unreleased client/studio files into external AI tools.
3. **Provenance & Integrity:** All distributable archives and bundles require SHA-256 manifests, verified signatures (GPG or SSHSIG), and pass/fail verification logs prior to publication.
4. **Least Privilege:** Default CI permissions are read-only (`contents: read`); mirroring and exports default to dry-run/safe modes and allowlisted destinations.
5. **Licensing & Attribution:** Code artifacts declare explicit licenses (e.g., MIT/Apache-2.0 dual license); creative works carry explicit terms and takedown/dispute records.
6. **Incident Response:** On suspected compromise, revoke credentials, preserve read-only evidence snapshots, rotate keys, and notify affected parties or counsel as required by law.
0123456789git@github.com0550git@github.com20PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_workflow_ordering.py
Draft a shell script that creates a signed git bundle with a SHA-256 manifest and verifies it before importing into my owned GitHub mirror repositories.
#!/usr/bin/env bash
# Create, sign, hash-manifest, verify, and mirror a Git bundle
# strictly to owned GitHub accounts (re1Lucky365, adpsnake7-beep, adpbetty).
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
SIG_FILE="${BUNDLE_FILE}.asc"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"

# Optional GPG key fingerprint (leave empty to use default signing key)
GPG_KEY_ID="${GPG_KEY_ID:-}"

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Override via env, e.g.:
#   MIRROR_TARGETS="git@github.com:re1Lucky365/my-repo.git git@github.com:adpbetty/my-repo.git"
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"   # 1 = verify only, 0 = actually push to mirrors

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }

require_cmd() {
    command -v "$1" >/dev/null 2>&1 || die "Required command not found: $1"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        if [[ "$owner" == "$allowed" ]]; then
            return 0
        fi
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

# --- Preflight ---
require_cmd git
require_cmd gpg
require_cmd sha256sum

[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. GPG-Sign the Bundle ---
info "Signing bundle with GPG"
GPG_ARGS=(--armor --detach-sign --output "$SIG_FILE")
if [[ -n "$GPG_KEY_ID" ]]; then
    GPG_ARGS+=(--local-user "$GPG_KEY_ID")
fi
gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"

# --- 3. Write Read-Only MANIFEST.sha256 ---
info "Generating MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum "$(basename "$BUNDLE_FILE")" "$(basename "$SIG_FILE")" > "$(basename "$MANIFEST_FILE")"
)

chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

info "Verifying GPG detached signature"
gpg --verify "$SIG_FILE" "$BUNDLE_FILE"

info "Verifying Git bundle integrity and prerequisites"
git -C "$SOURCE_REPO" bundle verify "$BUNDLE_FILE"

info "Bundle sealed and verified at: $BUNDLE_DIR"

# --- 5. Import into Owned GitHub Mirrors ---
if [[ -z "$MIRROR_TARGETS" ]]; then
    info "No MIRROR_TARGETS set; skipping mirror import."
    exit 0
fi

# Validate every target against the allowlist before pushing any
read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] Would push verified bundle to: $target"
    else
        info "Pushing verified bundle to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    fi
done

info "Done."
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
git@github.com
mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Yes everything 
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Let's find all and fix everything and make it better and more powerful and sophisticated and secure and clean and honest and fair and just and lawful and equal and lawful and safe and secure and protected legally worldwide for all
# 1. Offline pytest suite (workflow ordering, master pipeline, quarantine bundle)
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py

# 2. Create, sign, hash, and verify bundle locally
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh

# 3. Dry run against owned GitHub accounts
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh

# 4. Push only after dry run passes
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh
#!/usr/bin/env bash
# Hardened Git bundle export, signing (GPG or SSHSIG), SHA-256 sealing,
# verification, and allowlisted mirroring for owned accounts:
#   re1Lucky365, adpsnake7-beep, adpbetty
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

# Signing mode: "gpg" (default) or "ssh" (SSHSIG via ssh-keygen)
SIGN_MODE="${SIGN_MODE:-gpg}"
GPG_KEY_ID="${GPG_KEY_ID:-}"
SSH_SIGNING_KEY="${SSH_SIGNING_KEY:-}"          # Path to private key for signing
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"  # Path to allowed_signers for verify
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"

case "$SIGN_MODE" in
    gpg) SIG_FILE="${BUNDLE_FILE}.asc" ;;
    ssh) SIG_FILE="${BUNDLE_FILE}.sig" ;;
    *)   echo "ERROR: Unsupported SIGN_MODE: $SIGN_MODE" >&2; exit 1 ;;
esac

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Space-separated GitHub SSH or HTTPS .git URLs belonging to ALLOWED_OWNERS
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"         # 1 = verify only, 0 = push
PUSH_MODE="${PUSH_MODE:-safe}"    # "safe" (branches + tags) or "mirror" (destructive full mirror)

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        [[ "$owner" == "$allowed" ]] && return 0
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

json_escape() {
    local s="$1"
    s="${s//\\/\\\\}"
    s="${s//\"/\\\"}"
    printf '%s' "$s"
}

# --- Preflight ---
require_cmd git
require_cmd sha256sum
[[ "$SIGN_MODE" == "gpg" ]] && require_cmd gpg
[[ "$SIGN_MODE" == "ssh" ]] && require_cmd ssh-keygen

reject_symlink "$SOURCE_REPO"
reject_symlink "$OUT_ROOT"
[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle (--all) from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. Sign Bundle ---
if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Signing bundle with GPG (detached ASCII armor)"
    GPG_ARGS=(--batch --yes --armor --detach-sign --output "$SIG_FILE")
    [[ -n "$GPG_KEY_ID" ]] && GPG_ARGS+=(--local-user "$GPG_KEY_ID")
    gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"
else
    [[ -n "$SSH_SIGNING_KEY" ]] || die "SSH_SIGNING_KEY is required when SIGN_MODE=ssh"
    info "Signing bundle with SSHSIG"
    ssh-keygen -Y sign -n "$SSH_NAMESPACE" -f "$SSH_SIGNING_KEY" "$BUNDLE_FILE"
    [[ -f "${BUNDLE_FILE}.sig" ]] || die "Expected SSH signature ${BUNDLE_FILE}.sig"
fi

# --- 3. Compute Digests & Write Provenance + Manifest ---
BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print $1}')"
SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print $1}')"

cat > "$PROVENANCE_FILE" <<EOF
{
  "schema": "adpbetty.bundle.provenance/v1",
  "created_utc": "$(json_escape "$TIMESTAMP")",
  "repo_name": "$(json_escape "$REPO_NAME")",
  "license_spdx": "MIT OR Apache-2.0",
  "sign_mode": "$(json_escape "$SIGN_MODE")",
  "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "bundle_file": "$(json_escape "$(basename "$BUNDLE_FILE")")",
  "bundle_sha256": "$BUNDLE_SHA",
  "signature_file": "$(json_escape "$(basename "$SIG_FILE")")",
  "signature_sha256": "$SIG_SHA"
}
EOF

(
    cd "$BUNDLE_DIR"
    sha256sum \
        "$(basename "$BUNDLE_FILE")" \
        "$(basename "$SIG_FILE")" \
        "$(basename "$PROVENANCE_FILE")" \
        > "$(basename "$MANIFEST_FILE")"
)

# Lock artifacts read-only (0440) and directory (0550)
chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$PROVENANCE_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Verifying GPG detached signature"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
else
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required to verify SIGN_MODE=ssh"
    info "Verifying SSHSIG signature"
    ssh-keygen -Y verify -f "$SSH_ALLOWED_SIGNERS" -I "*" -n "$SSH_NAMESPACE" -s "$SIG_FILE" < "$BUNDLE_FILE"
fi

info "Verifying Git bundle integrity"
git bundle verify "$BUNDLE_FILE"

info "Sealed and verified bundle at: $BUNDLE_DIR"

# --- 5. Import into Allowlisted Owned Mirrors ---
[[ -n "$MIRROR_TARGETS" ]] || { info "No MIRROR_TARGETS set; stopping after verification."; exit 0; }

read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] (PUSH_MODE=${PUSH_MODE}) Would push verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" show-ref --heads --tags | head -n 20
    elif [[ "$PUSH_MODE" == "mirror" ]]; then
        info "Mirroring (destructive) verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    else
        info "Pushing branches and tags to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --prune "$target" 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
    fi
done

info "Mirror workflow complete."
#!/usr/bin/env bash
# Standalone offline verifier for sealed Git bundle export directories.
# Validates MANIFEST.sha256, PROVENANCE.json, GPG or SSHSIG signatures,
# and git bundle integrity without touching any remote.
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

BUNDLE_DIR="${1:-}"
[[ -n "$BUNDLE_DIR" ]] || {
    echo "Usage: $0 <bundle-export-dir>" >&2
    exit 2
}

# Optional verification overrides
SIGN_MODE="${SIGN_MODE:-}"                        # auto | gpg | ssh
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"
SSH_REVOCATION_LIST="${SSH_REVOCATION_LIST:-}"
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"
SSH_PRINCIPAL="${SSH_PRINCIPAL:-*}"
EXPECTED_LICENSE="${EXPECTED_LICENSE:-MIT OR Apache-2.0}"
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

die() { echo "FAIL: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

require_cmd sha256sum
require_cmd git
require_cmd python3

reject_symlink "$BUNDLE_DIR"
[[ -d "$BUNDLE_DIR" ]] || die "Bundle directory does not exist: $BUNDLE_DIR"

MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

for req in "$MANIFEST_FILE" "$PROVENANCE_FILE"; do
    reject_symlink "$req"
    [[ -f "$req" ]] || die "Missing required artifact: $req"
done

# --- 1. Parse & Validate PROVENANCE.json ---
info "Validating PROVENANCE.json schema and ownership metadata"
PROVENANCE_META="$(
    python3 - "$PROVENANCE_FILE" "$EXPECTED_LICENSE" "${ALLOWED_OWNERS[@]}" <<'PY'
import json
import sys

prov_path, expected_license, *allowed_owners = sys.argv[1:]
allowed_set = set(allowed_owners)

with open(prov_path, "r", encoding="utf-8") as f:
    data = json.load(f)

if not isinstance(data, dict):
    raise SystemExit("PROVENANCE.json must be a JSON object")

if data.get("schema") != "adpbetty.bundle.provenance/v1":
    raise SystemExit(f"Unexpected provenance schema: {data.get('schema')!r}")

if data.get("license_spdx") != expected_license:
    raise SystemExit(
        f"License mismatch: expected {expected_license!r}, got {data.get('license_spdx')!r}"
    )

sign_mode = data.get("sign_mode")
if sign_mode not in ("gpg", "ssh"):
    raise SystemExit(f"Invalid sign_mode in PROVENANCE.json: {sign_mode!r}")

owners = data.get("allowed_owners")
if not isinstance(owners, list) or not owners or not all(isinstance(o, str) for o in owners):
    raise SystemExit("allowed_owners must be a non-empty list of strings")

outside = sorted(set(owners) - allowed_set)
if outside:
    raise SystemExit(f"Provenance lists owners outside allowlist: {outside}")

for key in ("bundle_file", "bundle_sha256", "signature_file", "signature_sha256"):
    val = data.get(key)
    if not isinstance(val, str) or not val or "/" in val or "\\" in val:
        raise SystemExit(f"Invalid or unsafe filename/digest in {key}: {val!r}")

print(
    "\t".join([
        sign_mode,
        data["bundle_file"],
        data["bundle_sha256"].lower(),
        data["signature_file"],
        data["signature_sha256"].lower(),
    ])
)
PY
)"

IFS=$'\t' read -r PROV_SIGN_MODE BUNDLE_NAME PROV_BUNDLE_SHA SIG_NAME PROV_SIG_SHA <<< "$PROVENANCE_META"

MODE="${SIGN_MODE:-$PROV_SIGN_MODE}"
[[ "$MODE" == "$PROV_SIGN_MODE" ]] || die "SIGN_MODE ($MODE) disagrees with PROVENANCE.json ($PROV_SIGN_MODE)"

BUNDLE_FILE="${BUNDLE_DIR}/${BUNDLE_NAME}"
SIG_FILE="${BUNDLE_DIR}/${SIG_NAME}"
PROV_NAME="$(basename "$PROVENANCE_FILE")"

for art in "$BUNDLE_FILE" "$SIG_FILE"; do
    reject_symlink "$art"
    [[ -f "$art" ]] || die "Missing referenced artifact: $art"
done

# --- 2. Verify MANIFEST.sha256 Covers All Artifacts ---
info "Verifying MANIFEST.sha256 coverage and checksums"
python3 - "$MANIFEST_FILE" "$BUNDLE_NAME" "$SIG_NAME" "$PROV_NAME" <<'PY'
import sys

manifest_path, *required = sys.argv[1:]
seen = set()

with open(manifest_path, "r", encoding="utf-8") as f:
    for line in f:
        line = line.rstrip("\r\n")
        if not line:
            continue
        parts = line.split("  ", 1)
        if len(parts) != 2:
            parts = line.split(" *", 1)
        if len(parts) != 2:
            raise SystemExit(f"Malformed manifest line: {line!r}")
        digest, fname = parts
        if len(digest) != 64 or any(c not in "0123456789abcdefABCDEF" for c in digest):
            raise SystemExit(f"Invalid SHA-256 digest for {fname}: {digest}")
        seen.add(fname)

missing = [name for name in required if name not in seen]
if missing:
    raise SystemExit(f"MANIFEST.sha256 missing required entries: {missing}")
PY

(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "MANIFEST.sha256"
)

# --- 3. Cross-Check PROVENANCE.json Digests Against Actual Files ---
info "Cross-checking PROVENANCE.json digests"
ACTUAL_BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print tolower($1)}')"
ACTUAL_SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print tolower($1)}')"

[[ "$ACTUAL_BUNDLE_SHA" == "$PROV_BUNDLE_SHA" ]] \
    || die "Bundle SHA-256 mismatch (provenance=${PROV_BUNDLE_SHA}, actual=${ACTUAL_BUNDLE_SHA})"
[[ "$ACTUAL_SIG_SHA" == "$PROV_SIG_SHA" ]] \
    || die "Signature SHA-256 mismatch (provenance=${PROV_SIG_SHA}, actual=${ACTUAL_SIG_SHA})"

# --- 4. Verify Cryptographic Signature (GPG or SSHSIG) ---
if [[ "$MODE" == "gpg" ]]; then
    require_cmd gpg
    info "Verifying GPG detached signature: $SIG_NAME"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
elif [[ "$MODE" == "ssh" ]]; then
    require_cmd ssh-keygen
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required for SSHSIG verification"
    reject_symlink "$SSH_ALLOWED_SIGNERS"
    [[ -f "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS not found: $SSH_ALLOWED_SIGNERS"

    SSH_ARGS=(-Y verify -f "$SSH_ALLOWED_SIGNERS" -I "$SSH_PRINCIPAL" -n "$SSH_NAMESPACE" -s "$SIG_FILE")
    if [[ -n "$SSH_REVOCATION_LIST" ]]; then
        reject_symlink "$SSH_REVOCATION_LIST"
        [[ -f "$SSH_REVOCATION_LIST" ]] || die "SSH_REVOCATION_LIST not found: $SSH_REVOCATION_LIST"
        SSH_ARGS+=(-r "$SSH_REVOCATION_LIST")
    fi

    info "Verifying SSHSIG signature: $SIG_NAME"
    ssh-keygen "${SSH_ARGS[@]}" < "$BUNDLE_FILE"
else
    die "Unsupported verification mode: $MODE"
fi

# --- 5. Verify Git Bundle Integrity ---
info "Verifying Git bundle integrity: $0550PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_workflow_ordering.py
Draft a shell script that creates a signed git bundle with a SHA-256 manifest and verifies it before importing into my owned GitHub mirror repositories.
#!/usr/bin/env bash
# Create, sign, hash-manifest, verify, and mirror a Git bundle
# strictly to owned GitHub accounts (re1Lucky365, adpsnake7-beep, adpbetty).
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
SIG_FILE="${BUNDLE_FILE}.asc"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"

# Optional GPG key fingerprint (leave empty to use default signing key)
GPG_KEY_ID="${GPG_KEY_ID:-}"

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Override via env, e.g.:
#   MIRROR_TARGETS="git@github.com:re1Lucky365/my-repo.git git@github.com:adpbetty/my-repo.git"
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"   # 1 = verify only, 0 = actually push to mirrors

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }

require_cmd() {
    command -v "$1" >/dev/null 2>&1 || die "Required command not found: $1"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        if [[ "$owner" == "$allowed" ]]; then
            return 0
        fi
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

# --- Preflight ---
require_cmd git
require_cmd gpg
require_cmd sha256sum

[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. GPG-Sign the Bundle ---
info "Signing bundle with GPG"
GPG_ARGS=(--armor --detach-sign --output "$SIG_FILE")
if [[ -n "$GPG_KEY_ID" ]]; then
    GPG_ARGS+=(--local-user "$GPG_KEY_ID")
fi
gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"

# --- 3. Write Read-Only MANIFEST.sha256 ---
info "Generating MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum "$(basename "$BUNDLE_FILE")" "$(basename "$SIG_FILE")" > "$(basename "$MANIFEST_FILE")"
)

chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

info "Verifying GPG detached signature"
gpg --verify "$SIG_FILE" "$BUNDLE_FILE"

info "Verifying Git bundle integrity and prerequisites"
git -C "$SOURCE_REPO" bundle verify "$BUNDLE_FILE"

info "Bundle sealed and verified at: $BUNDLE_DIR"

# --- 5. Import into Owned GitHub Mirrors ---
if [[ -z "$MIRROR_TARGETS" ]]; then
    info "No MIRROR_TARGETS set; skipping mirror import."
    exit 0
fi

# Validate every target against the allowlist before pushing any
read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] Would push verified bundle to: $target"
    else
        info "Pushing verified bundle to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    fi
done

info "Done."
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
git@github.com
mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Yes everything 
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Let's find all and fix everything and make it better and more powerful and sophisticated and secure and clean and honest and fair and just and lawful and equal and lawful and safe and secure and protected legally worldwide for all
# 1. Offline pytest suite (workflow ordering, master pipeline, quarantine bundle)
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py

# 2. Create, sign, hash, and verify bundle locally
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh

# 3. Dry run against owned GitHub accounts
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh

# 4. Push only after dry run passes
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh
#!/usr/bin/env bash
# Hardened Git bundle export, signing (GPG or SSHSIG), SHA-256 sealing,
# verification, and allowlisted mirroring for owned accounts:
#   re1Lucky365, adpsnake7-beep, adpbetty
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

# Signing mode: "gpg" (default) or "ssh" (SSHSIG via ssh-keygen)
SIGN_MODE="${SIGN_MODE:-gpg}"
GPG_KEY_ID="${GPG_KEY_ID:-}"
SSH_SIGNING_KEY="${SSH_SIGNING_KEY:-}"          # Path to private key for signing
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"  # Path to allowed_signers for verify
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"

case "$SIGN_MODE" in
    gpg) SIG_FILE="${BUNDLE_FILE}.asc" ;;
    ssh) SIG_FILE="${BUNDLE_FILE}.sig" ;;
    *)   echo "ERROR: Unsupported SIGN_MODE: $SIGN_MODE" >&2; exit 1 ;;
esac

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Space-separated GitHub SSH or HTTPS .git URLs belonging to ALLOWED_OWNERS
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"         # 1 = verify only, 0 = push
PUSH_MODE="${PUSH_MODE:-safe}"    # "safe" (branches + tags) or "mirror" (destructive full mirror)

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        [[ "$owner" == "$allowed" ]] && return 0
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

json_escape() {
    local s="$1"
    s="${s//\\/\\\\}"
    s="${s//\"/\\\"}"
    printf '%s' "$s"
}

# --- Preflight ---
require_cmd git
require_cmd sha256sum
[[ "$SIGN_MODE" == "gpg" ]] && require_cmd gpg
[[ "$SIGN_MODE" == "ssh" ]] && require_cmd ssh-keygen

reject_symlink "$SOURCE_REPO"
reject_symlink "$OUT_ROOT"
[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle (--all) from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. Sign Bundle ---
if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Signing bundle with GPG (detached ASCII armor)"
    GPG_ARGS=(--batch --yes --armor --detach-sign --output "$SIG_FILE")
    [[ -n "$GPG_KEY_ID" ]] && GPG_ARGS+=(--local-user "$GPG_KEY_ID")
    gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"
else
    [[ -n "$SSH_SIGNING_KEY" ]] || die "SSH_SIGNING_KEY is required when SIGN_MODE=ssh"
    info "Signing bundle with SSHSIG"
    ssh-keygen -Y sign -n "$SSH_NAMESPACE" -f "$SSH_SIGNING_KEY" "$BUNDLE_FILE"
    [[ -f "${BUNDLE_FILE}.sig" ]] || die "Expected SSH signature ${BUNDLE_FILE}.sig"
fi

# --- 3. Compute Digests & Write Provenance + Manifest ---
BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print $1}')"
SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print $1}')"

cat > "$PROVENANCE_FILE" <<EOF
{
  "schema": "adpbetty.bundle.provenance/v1",
  "created_utc": "$(json_escape "$TIMESTAMP")",
  "repo_name": "$(json_escape "$REPO_NAME")",
  "license_spdx": "MIT OR Apache-2.0",
  "sign_mode": "$(json_escape "$SIGN_MODE")",
  "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "bundle_file": "$(json_escape "$(basename "$BUNDLE_FILE")")",
  "bundle_sha256": "$BUNDLE_SHA",
  "signature_file": "$(json_escape "$(basename "$SIG_FILE")")",
  "signature_sha256": "$SIG_SHA"
}
EOF

(
    cd "$BUNDLE_DIR"
    sha256sum \
        "$(basename "$BUNDLE_FILE")" \
        "$(basename "$SIG_FILE")" \
        "$(basename "$PROVENANCE_FILE")" \
        > "$(basename "$MANIFEST_FILE")"
)

# Lock artifacts read-only (0440) and directory (0550)
chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$PROVENANCE_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Verifying GPG detached signature"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
else
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required to verify SIGN_MODE=ssh"
    info "Verifying SSHSIG signature"
    ssh-keygen -Y verify -f "$SSH_ALLOWED_SIGNERS" -I "*" -n "$SSH_NAMESPACE" -s "$SIG_FILE" < "$BUNDLE_FILE"
fi

info "Verifying Git bundle integrity"
git bundle verify "$BUNDLE_FILE"

info "Sealed and verified bundle at: $BUNDLE_DIR"

# --- 5. Import into Allowlisted Owned Mirrors ---
[[ -n "$MIRROR_TARGETS" ]] || { info "No MIRROR_TARGETS set; stopping after verification."; exit 0; }

read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] (PUSH_MODE=${PUSH_MODE}) Would push verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" show-ref --heads --tags | head -n 20
    elif [[ "$PUSH_MODE" == "mirror" ]]; then
        info "Mirroring (destructive) verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    else
        info "Pushing branches and tags to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --prune "$target" 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
    fi
done

info "Mirror workflow complete."
#!/usr/bin/env bash
# Standalone offline verifier for sealed Git bundle export directories.
# Validates MANIFEST.sha256, PROVENANCE.json, GPG or SSHSIG signatures,
# and git bundle integrity without touching any remote.
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

BUNDLE_DIR="${1:-}"
[[ -n "$BUNDLE_DIR" ]] || {
    echo "Usage: $0 <bundle-export-dir>" >&2
    exit 2
}

# Optional verification overrides
SIGN_MODE="${SIGN_MODE:-}"                        # auto | gpg | ssh
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"
SSH_REVOCATION_LIST="${SSH_REVOCATION_LIST:-}"
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"
SSH_PRINCIPAL="${SSH_PRINCIPAL:-*}"
EXPECTED_LICENSE="${EXPECTED_LICENSE:-MIT OR Apache-2.0}"
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

die() { echo "FAIL: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

require_cmd sha256sum
require_cmd git
require_cmd python3

reject_symlink "$BUNDLE_DIR"
[[ -d "$BUNDLE_DIR" ]] || die "Bundle directory does not exist: $BUNDLE_DIR"

MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

for req in "$MANIFEST_FILE" "$PROVENANCE_FILE"; do
    reject_symlink "$req"
    [[ -f "$req" ]] || die "Missing required artifact: $req"
done

# --- 1. Parse & Validate PROVENANCE.json ---
info "Validating PROVENANCE.json schema and ownership metadata"
PROVENANCE_META="$(
    python3 - "$PROVENANCE_FILE" "$EXPECTED_LICENSE" "${ALLOWED_OWNERS[@]}" <<'PY'
import json
import sys

prov_path, expected_license, *allowed_owners = sys.argv[1:]
allowed_set = set(allowed_owners)

with open(prov_path, "r", encoding="utf-8") as f:
    data = json.load(f)

if not isinstance(data, dict):
    raise SystemExit("PROVENANCE.json must be a JSON object")

if data.get("schema") != "adpbetty.bundle.provenance/v1":
    raise SystemExit(f"Unexpected provenance schema: {data.get('schema')!r}")

if data.get("license_spdx") != expected_license:
    raise SystemExit(
        f"License mismatch: expected {expected_license!r}, got {data.get('license_spdx')!r}"
    )

sign_mode = data.get("sign_mode")
if sign_mode not in ("gpg", "ssh"):
    raise SystemExit(f"Invalid sign_mode in PROVENANCE.json: {sign_mode!r}")

owners = data.get("allowed_owners")
if not isinstance(owners, list) or not owners or not all(isinstance(o, str) for o in owners):
    raise SystemExit("allowed_owners must be a non-empty list of strings")

outside = sorted(set(owners) - allowed_set)
if outside:
    raise SystemExit(f"Provenance lists owners outside allowlist: {outside}")

for key in ("bundle_file", "bundle_sha256", "signature_file", "signature_sha256"):
    val = data.get(key)
    if not isinstance(val, str) or not val or "/" in val or "\\" in val:
        raise SystemExit(f"Invalid or unsafe filename/digest in {key}: {val!r}")

print(
    "\t".join([
        sign_mode,
        data["bundle_file"],
        data["bundle_sha256"].lower(),
        data["signature_file"],
        data["signature_sha256"].lower(),
    ])
)
PY
)"

IFS=$'\t' read -r PROV_SIGN_MODE BUNDLE_NAME PROV_BUNDLE_SHA SIG_NAME PROV_SIG_SHA <<< "$PROVENANCE_META"

MODE="${SIGN_MODE:-$PROV_SIGN_MODE}"
[[ "$MODE" == "$PROV_SIGN_MODE" ]] || die "SIGN_MODE ($MODE) disagrees with PROVENANCE.json ($PROV_SIGN_MODE)"

BUNDLE_FILE="${BUNDLE_DIR}/${BUNDLE_NAME}"
SIG_FILE="${BUNDLE_DIR}/${SIG_NAME}"
PROV_NAME="$(basename "$PROVENANCE_FILE")"

for art in "$BUNDLE_FILE" "$SIG_FILE"; do
    reject_symlink "$art"
    [[ -f "$art" ]] || die "Missing referenced artifact: $art"
done

# --- 2. Verify MANIFEST.sha256 Covers All Artifacts ---
info "Verifying MANIFEST.sha256 coverage and checksums"
python3 - "$MANIFEST_FILE" "$BUNDLE_NAME" "$SIG_NAME" "$PROV_NAME" <<'PY'
import sys

manifest_path, *required = sys.argv[1:]
seen = set()

with open(manifest_path, "r", encoding="utf-8") as f:
    for line in f:
        line = line.rstrip("\r\n")
        if not line:
            continue
        parts = line.split("  ", 1)
        if len(parts) != 2:
            parts = line.split(" *", 1)
        if len(parts) != 2:
            raise SystemExit(f"Malformed manifest line: {line!r}")
        digest, fname = parts
        if len(digest) != 64 or any(c not in "0123456789abcdefABCDEF" for c in digest):
            raise SystemExit(f"Invalid SHA-256 digest for {fname}: {digest}")
        seen.add(fname)

missing = [name for name in required if name not in seen]
if missing:
    raise SystemExit(f"MANIFEST.sha256 missing required entries: {missing}")
PY

(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "MANIFEST.sha256"
)

# --- 3. Cross-Check PROVENANCE.json Digests Against Actual Files ---
info "Cross-checking PROVENANCE.json digests"
ACTUAL_BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print tolower($1)}')"
ACTUAL_SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print tolower($1)}')"

[[ "$ACTUAL_BUNDLE_SHA" == "$PROV_BUNDLE_SHA" ]] \
    || die "Bundle SHA-256 mismatch (provenance=${PROV_BUNDLE_SHA}, actual=${ACTUAL_BUNDLE_SHA})"
[[ "$ACTUAL_SIG_SHA" == "$PROV_SIG_SHA" ]] \
    || die "Signature SHA-256 mismatch (provenance=${PROV_SIG_SHA}, actual=${ACTUAL_SIG_SHA})"

# --- 4. Verify Cryptographic Signature (GPG or SSHSIG) ---
if [[ "$MODE" == "gpg" ]]; then
    require_cmd gpg
    info "Verifying GPG detached signature: $SIG_NAME"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
elif [[ "$MODE" == "ssh" ]]; then
    require_cmd ssh-keygen
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required for SSHSIG verification"
    reject_symlink "$SSH_ALLOWED_SIGNERS"
    [[ -f "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS not found: $SSH_ALLOWED_SIGNERS"

    SSH_ARGS=(-Y verify -f "$SSH_ALLOWED_SIGNERS" -I "$SSH_PRINCIPAL" -n "$SSH_NAMESPACE" -s "$SIG_FILE")
    if [[ -n "$SSH_REVOCATION_LIST" ]]; then
        reject_symlink "$SSH_REVOCATION_LIST"
        [[ -f "$SSH_REVOCATION_LIST" ]] || die "SSH_REVOCATION_LIST not found: $SSH_REVOCATION_LIST"
        SSH_ARGS+=(-r "$SSH_REVOCATION_LIST")
    fi

    info "Verifying SSHSIG signature: $SIG_NAME"
    ssh-keygen "${SSH_ARGS[@]}" < "$BUNDLE_FILE"
else
    die "Unsupported verification mode: $MODE"
fi

# --- 5. Verify Git Bundle Integrity ---
info "Verifying Git bundle integrity: $0027PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_workflow_ordering.py
Draft a shell script that creates a signed git bundle with a SHA-256 manifest and verifies it before importing into my owned GitHub mirror repositories.
#!/usr/bin/env bash
# Create, sign, hash-manifest, verify, and mirror a Git bundle
# strictly to owned GitHub accounts (re1Lucky365, adpsnake7-beep, adpbetty).
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
SIG_FILE="${BUNDLE_FILE}.asc"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"

# Optional GPG key fingerprint (leave empty to use default signing key)
GPG_KEY_ID="${GPG_KEY_ID:-}"

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Override via env, e.g.:
#   MIRROR_TARGETS="git@github.com:re1Lucky365/my-repo.git git@github.com:adpbetty/my-repo.git"
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"   # 1 = verify only, 0 = actually push to mirrors

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }

require_cmd() {
    command -v "$1" >/dev/null 2>&1 || die "Required command not found: $1"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        if [[ "$owner" == "$allowed" ]]; then
            return 0
        fi
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

# --- Preflight ---
require_cmd git
require_cmd gpg
require_cmd sha256sum

[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. GPG-Sign the Bundle ---
info "Signing bundle with GPG"
GPG_ARGS=(--armor --detach-sign --output "$SIG_FILE")
if [[ -n "$GPG_KEY_ID" ]]; then
    GPG_ARGS+=(--local-user "$GPG_KEY_ID")
fi
gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"

# --- 3. Write Read-Only MANIFEST.sha256 ---
info "Generating MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum "$(basename "$BUNDLE_FILE")" "$(basename "$SIG_FILE")" > "$(basename "$MANIFEST_FILE")"
)

chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

info "Verifying GPG detached signature"
gpg --verify "$SIG_FILE" "$BUNDLE_FILE"

info "Verifying Git bundle integrity and prerequisites"
git -C "$SOURCE_REPO" bundle verify "$BUNDLE_FILE"

info "Bundle sealed and verified at: $BUNDLE_DIR"

# --- 5. Import into Owned GitHub Mirrors ---
if [[ -z "$MIRROR_TARGETS" ]]; then
    info "No MIRROR_TARGETS set; skipping mirror import."
    exit 0
fi

# Validate every target against the allowlist before pushing any
read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] Would push verified bundle to: $target"
    else
        info "Pushing verified bundle to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    fi
done

info "Done."
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
git@github.com
mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Yes everything 
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Let's find all and fix everything and make it better and more powerful and sophisticated and secure and clean and honest and fair and just and lawful and equal and lawful and safe and secure and protected legally worldwide for all
# 1. Offline pytest suite (workflow ordering, master pipeline, quarantine bundle)
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py

# 2. Create, sign, hash, and verify bundle locally
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh

# 3. Dry run against owned GitHub accounts
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh

# 4. Push only after dry run passes
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh
#!/usr/bin/env bash
# Hardened Git bundle export, signing (GPG or SSHSIG), SHA-256 sealing,
# verification, and allowlisted mirroring for owned accounts:
#   re1Lucky365, adpsnake7-beep, adpbetty
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

# Signing mode: "gpg" (default) or "ssh" (SSHSIG via ssh-keygen)
SIGN_MODE="${SIGN_MODE:-gpg}"
GPG_KEY_ID="${GPG_KEY_ID:-}"
SSH_SIGNING_KEY="${SSH_SIGNING_KEY:-}"          # Path to private key for signing
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"  # Path to allowed_signers for verify
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"

case "$SIGN_MODE" in
    gpg) SIG_FILE="${BUNDLE_FILE}.asc" ;;
    ssh) SIG_FILE="${BUNDLE_FILE}.sig" ;;
    *)   echo "ERROR: Unsupported SIGN_MODE: $SIGN_MODE" >&2; exit 1 ;;
esac

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Space-separated GitHub SSH or HTTPS .git URLs belonging to ALLOWED_OWNERS
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"         # 1 = verify only, 0 = push
PUSH_MODE="${PUSH_MODE:-safe}"    # "safe" (branches + tags) or "mirror" (destructive full mirror)

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        [[ "$owner" == "$allowed" ]] && return 0
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

json_escape() {
    local s="$1"
    s="${s//\\/\\\\}"
    s="${s//\"/\\\"}"
    printf '%s' "$s"
}

# --- Preflight ---
require_cmd git
require_cmd sha256sum
[[ "$SIGN_MODE" == "gpg" ]] && require_cmd gpg
[[ "$SIGN_MODE" == "ssh" ]] && require_cmd ssh-keygen

reject_symlink "$SOURCE_REPO"
reject_symlink "$OUT_ROOT"
[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle (--all) from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. Sign Bundle ---
if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Signing bundle with GPG (detached ASCII armor)"
    GPG_ARGS=(--batch --yes --armor --detach-sign --output "$SIG_FILE")
    [[ -n "$GPG_KEY_ID" ]] && GPG_ARGS+=(--local-user "$GPG_KEY_ID")
    gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"
else
    [[ -n "$SSH_SIGNING_KEY" ]] || die "SSH_SIGNING_KEY is required when SIGN_MODE=ssh"
    info "Signing bundle with SSHSIG"
    ssh-keygen -Y sign -n "$SSH_NAMESPACE" -f "$SSH_SIGNING_KEY" "$BUNDLE_FILE"
    [[ -f "${BUNDLE_FILE}.sig" ]] || die "Expected SSH signature ${BUNDLE_FILE}.sig"
fi

# --- 3. Compute Digests & Write Provenance + Manifest ---
BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print $1}')"
SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print $1}')"

cat > "$PROVENANCE_FILE" <<EOF
{
  "schema": "adpbetty.bundle.provenance/v1",
  "created_utc": "$(json_escape "$TIMESTAMP")",
  "repo_name": "$(json_escape "$REPO_NAME")",
  "license_spdx": "MIT OR Apache-2.0",
  "sign_mode": "$(json_escape "$SIGN_MODE")",
  "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "bundle_file": "$(json_escape "$(basename "$BUNDLE_FILE")")",
  "bundle_sha256": "$BUNDLE_SHA",
  "signature_file": "$(json_escape "$(basename "$SIG_FILE")")",
  "signature_sha256": "$SIG_SHA"
}
EOF

(
    cd "$BUNDLE_DIR"
    sha256sum \
        "$(basename "$BUNDLE_FILE")" \
        "$(basename "$SIG_FILE")" \
        "$(basename "$PROVENANCE_FILE")" \
        > "$(basename "$MANIFEST_FILE")"
)

# Lock artifacts read-only (0440) and directory (0550)
chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$PROVENANCE_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Verifying GPG detached signature"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
else
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required to verify SIGN_MODE=ssh"
    info "Verifying SSHSIG signature"
    ssh-keygen -Y verify -f "$SSH_ALLOWED_SIGNERS" -I "*" -n "$SSH_NAMESPACE" -s "$SIG_FILE" < "$BUNDLE_FILE"
fi

info "Verifying Git bundle integrity"
git bundle verify "$BUNDLE_FILE"

info "Sealed and verified bundle at: $BUNDLE_DIR"

# --- 5. Import into Allowlisted Owned Mirrors ---
[[ -n "$MIRROR_TARGETS" ]] || { info "No MIRROR_TARGETS set; stopping after verification."; exit 0; }

read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] (PUSH_MODE=${PUSH_MODE}) Would push verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" show-ref --heads --tags | head -n 20
    elif [[ "$PUSH_MODE" == "mirror" ]]; then
        info "Mirroring (destructive) verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    else
        info "Pushing branches and tags to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --prune "$target" 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
    fi
done

info "Mirror workflow complete."
#!/usr/bin/env bash
# Standalone offline verifier for sealed Git bundle export directories.
# Validates MANIFEST.sha256, PROVENANCE.json, GPG or SSHSIG signatures,
# and git bundle integrity without touching any remote.
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

BUNDLE_DIR="${1:-}"
[[ -n "$BUNDLE_DIR" ]] || {
    echo "Usage: $0 <bundle-export-dir>" >&2
    exit 2
}

# Optional verification overrides
SIGN_MODE="${SIGN_MODE:-}"                        # auto | gpg | ssh
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"
SSH_REVOCATION_LIST="${SSH_REVOCATION_LIST:-}"
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"
SSH_PRINCIPAL="${SSH_PRINCIPAL:-*}"
EXPECTED_LICENSE="${EXPECTED_LICENSE:-MIT OR Apache-2.0}"
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

die() { echo "FAIL: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

require_cmd sha256sum
require_cmd git
require_cmd python3

reject_symlink "$BUNDLE_DIR"
[[ -d "$BUNDLE_DIR" ]] || die "Bundle directory does not exist: $BUNDLE_DIR"

MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

for req in "$MANIFEST_FILE" "$PROVENANCE_FILE"; do
    reject_symlink "$req"
    [[ -f "$req" ]] || die "Missing required artifact: $req"
done

# --- 1. Parse & Validate PROVENANCE.json ---
info "Validating PROVENANCE.json schema and ownership metadata"
PROVENANCE_META="$(
    python3 - "$PROVENANCE_FILE" "$EXPECTED_LICENSE" "${ALLOWED_OWNERS[@]}" <<'PY'
import json
import sys

prov_path, expected_license, *allowed_owners = sys.argv[1:]
allowed_set = set(allowed_owners)

with open(prov_path, "r", encoding="utf-8") as f:
    data = json.load(f)

if not isinstance(data, dict):
    raise SystemExit("PROVENANCE.json must be a JSON object")

if data.get("schema") != "adpbetty.bundle.provenance/v1":
    raise SystemExit(f"Unexpected provenance schema: {data.get('schema')!r}")

if data.get("license_spdx") != expected_license:
    raise SystemExit(
        f"License mismatch: expected {expected_license!r}, got {data.get('license_spdx')!r}"
    )

sign_mode = data.get("sign_mode")
if sign_mode not in ("gpg", "ssh"):
    raise SystemExit(f"Invalid sign_mode in PROVENANCE.json: {sign_mode!r}")

owners = data.get("allowed_owners")
if not isinstance(owners, list) or not owners or not all(isinstance(o, str) for o in owners):
    raise SystemExit("allowed_owners must be a non-empty list of strings")

outside = sorted(set(owners) - allowed_set)
if outside:
    raise SystemExit(f"Provenance lists owners outside allowlist: {outside}")

for key in ("bundle_file", "bundle_sha256", "signature_file", "signature_sha256"):
    val = data.get(key)
    if not isinstance(val, str) or not val or "/" in val or "\\" in val:
        raise SystemExit(f"Invalid or unsafe filename/digest in {key}: {val!r}")

print(
    "\t".join([
        sign_mode,
        data["bundle_file"],
        data["bundle_sha256"].lower(),
        data["signature_file"],
        data["signature_sha256"].lower(),
    ])
)
PY
)"

IFS=$'\t' read -r PROV_SIGN_MODE BUNDLE_NAME PROV_BUNDLE_SHA SIG_NAME PROV_SIG_SHA <<< "$PROVENANCE_META"

MODE="${SIGN_MODE:-$PROV_SIGN_MODE}"
[[ "$MODE" == "$PROV_SIGN_MODE" ]] || die "SIGN_MODE ($MODE) disagrees with PROVENANCE.json ($PROV_SIGN_MODE)"

BUNDLE_FILE="${BUNDLE_DIR}/${BUNDLE_NAME}"
SIG_FILE="${BUNDLE_DIR}/${SIG_NAME}"
PROV_NAME="$(basename "$PROVENANCE_FILE")"

for art in "$BUNDLE_FILE" "$SIG_FILE"; do
    reject_symlink "$art"
    [[ -f "$art" ]] || die "Missing referenced artifact: $art"
done

# --- 2. Verify MANIFEST.sha256 Covers All Artifacts ---
info "Verifying MANIFEST.sha256 coverage and checksums"
python3 - "$MANIFEST_FILE" "$BUNDLE_NAME" "$SIG_NAME" "$PROV_NAME" <<'PY'
import sys

manifest_path, *required = sys.argv[1:]
seen = set()

with open(manifest_path, "r", encoding="utf-8") as f:
    for line in f:
        line = line.rstrip("\r\n")
        if not line:
            continue
        parts = line.split("  ", 1)
        if len(parts) != 2:
            parts = line.split(" *", 1)
        if len(parts) != 2:
            raise SystemExit(f"Malformed manifest line: {line!r}")
        digest, fname = parts
        if len(digest) != 64 or any(c not in "0123456789abcdefABCDEF" for c in digest):
            raise SystemExit(f"Invalid SHA-256 digest for {fname}: {digest}")
        seen.add(fname)

missing = [name for name in required if name not in seen]
if missing:
    raise SystemExit(f"MANIFEST.sha256 missing required entries: {missing}")
PY

(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "MANIFEST.sha256"
)

# --- 3. Cross-Check PROVENANCE.json Digests Against Actual Files ---
info "Cross-checking PROVENANCE.json digests"
ACTUAL_BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print tolower($1)}')"
ACTUAL_SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print tolower($1)}')"

[[ "$ACTUAL_BUNDLE_SHA" == "$PROV_BUNDLE_SHA" ]] \
    || die "Bundle SHA-256 mismatch (provenance=${PROV_BUNDLE_SHA}, actual=${ACTUAL_BUNDLE_SHA})"
[[ "$ACTUAL_SIG_SHA" == "$PROV_SIG_SHA" ]] \
    || die "Signature SHA-256 mismatch (provenance=${PROV_SIG_SHA}, actual=${ACTUAL_SIG_SHA})"

# --- 4. Verify Cryptographic Signature (GPG or SSHSIG) ---
if [[ "$MODE" == "gpg" ]]; then
    require_cmd gpg
    info "Verifying GPG detached signature: $SIG_NAME"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
elif [[ "$MODE" == "ssh" ]]; then
    require_cmd ssh-keygen
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required for SSHSIG verification"
    reject_symlink "$SSH_ALLOWED_SIGNERS"
    [[ -f "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS not found: $SSH_ALLOWED_SIGNERS"

    SSH_ARGS=(-Y verify -f "$SSH_ALLOWED_SIGNERS" -I "$SSH_PRINCIPAL" -n "$SSH_NAMESPACE" -s "$SIG_FILE")
    if [[ -n "$SSH_REVOCATION_LIST" ]]; then
        reject_symlink "$SSH_REVOCATION_LIST"
        [[ -f "$SSH_REVOCATION_LIST" ]] || die "SSH_REVOCATION_LIST not found: $SSH_REVOCATION_LIST"
        SSH_ARGS+=(-r "$SSH_REVOCATION_LIST")
    fi

    info "Verifying SSHSIG signature: $SIG_NAME"
    ssh-keygen "${SSH_ARGS[@]}" < "$BUNDLE_FILE"
else
    die "Unsupported verification mode: $MODE"
fi

# --- 5. Verify Git Bundle Integrity ---
info "Verifying Git bundle integrity: $20PROVENANCE.json20PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py \
  tests/test_workflow_ordering.py
20git@github.com20from __future__ import annotations

import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
BUNDLE_SCRIPT = REPO_ROOT / "scripts" / "bundle_and_mirror.sh"


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim so signing/verification never needs a keyring."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        'out=""\n'
        'sig=""\n'
        'data=""\n'
        'mode=""\n'
        "while [[ $# -gt 0 ]]; do\n"
        '  case "$1" in\n'
        '    --detach-sign) mode="sign"; shift ;;\n'
        '    --verify) mode="verify"; shift; sig="${1:-}"; data="${2:-}"; break ;;\n'
        '    --output) shift; out="${1:-}"; shift ;;\n'
        "    *) shift ;;\n"
        "  esac\n"
        "done\n"
        'if [[ "$mode" == "sign" ]]; then\n'
        '  [[ -n "$out" ]] || exit 1\n'
        '  printf "VALID-OFFLINE-GPG-SIG\\n" > "$out"\n'
        "  exit 0\n"
        "fi\n"
        'if [[ "$mode" == "verify" ]]; then\n'
        '  [[ -n "$sig" && -f "$sig" ]] || exit 1\n'
        '  [[ -n "$data" && -f "$data" ]] || exit 1\n'
        '  grep -q "^VALID-OFFLINE-GPG-SIG$" "$sig"\n'
        "  exit 0\n"
        "fi\n"
        "exit 1\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _init_repo_with_file(repo_dir: Path, rel_name: str, content: str) -> None:
    repo_dir.mkdir(parents=True, exist_ok=True)
    subprocess.run(["git", "init", "-b", "main"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "config", "user.email", "test@example.invalid"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    subprocess.run(
        ["git", "config", "user.name", "Vault Test"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    target = repo_dir / rel_name
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(content, encoding="utf-8")
    subprocess.run(["git", "add", rel_name], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add fixture file"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )


def _run_bundle_script(
    source_repo: Path,
    out_root: Path,
    fake_bin: Path,
    scan_mode: str = "strict",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    env["SOURCE_REPO"] = str(source_repo)
    env["REPO_NAME"] = "adpbetty-one-way-vault"
    env["OUT_ROOT"] = str(out_root)
    env["SIGN_MODE"] = "gpg"
    env["SECRET_SCAN_MODE"] = scan_mode
    env["SECRET_SCAN_ENGINE"] = "builtin"
    env["REQUIRE_EXTERNAL_SCANNER"] = "0"
    env["DRY_RUN"] = "1"
    return subprocess.run(
        ["bash", str(BUNDLE_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


@pytest.mark.parametrize(
    ("case_name", "rel_path", "secret_payload"),
    [
        (
            "private-key-pem",
            "keys/id_rsa",
            "-----BEGIN OPENSSH PRIVATE KEY-----\nfake-key-material\n-----END OPENSSH PRIVATE KEY-----\n",
        ),
        (
            "github-pat",
            "config/token.txt",
            "ghp_1234567890abcdefghijklmnopqrstuvwx\n",
        ),
        (
            "aws-access-key",
            "config/aws.env",
            "AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n",
        ),
    ],
)
def test_bundle_script_blocks_export_on_tracked_secret(
    tmp_path: Path,
    case_name: str,
    rel_path: str,
    secret_payload: str,
):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / f"repo-{case_name}"
    out_root = tmp_path / f"exports-{case_name}"
    _init_repo_with_file(repo_dir, rel_path, secret_payload)

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode != 0, f"Expected export to fail for {case_name}"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Offline secret scan blocked bundle export" in combined
    created_dirs = list(out_root.iterdir()) if out_root.exists() else []
    assert created_dirs == [], f"Expected no bundle export dir on block, got: {created_dirs}"


def test_bundle_script_allows_clean_repo_export(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-clean"
    out_root = tmp_path / "exports-clean"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected clean export to pass, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()
# 1. Run workflow ordering and bundle-verification tests offline
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_verify_bundle.py

# 2. Export, sign, seal, and verify a bundle locally
chmod 0750 scripts/bundle_and_mirror.sh scripts/verify_bundle.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh

# 3. Audit the latest export directory offline (no remote access)
LATEST_BUNDLE="$(find ./bundle-exports -mindepth 1 -maxdepth 1 -type d | sort | tail -n 1)"
./scripts/verify_bundle.sh "$LATEST_BUNDLE"
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_verify_bundle.py
from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"


def _sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def _write_manifest(bundle_dir: Path, names: list[str]) -> Path:
    lines = []
    for name in names:
        digest = _sha256_file(bundle_dir / name)
        lines.append(f"{digest}  {name}")
    manifest_path = bundle_dir / "MANIFEST.sha256"
    manifest_path.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest_path


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim that accepts valid detached signatures."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        'sig=""\n'
        'data=""\n'
        "while [[ $# -gt 0 ]]; do\n"
        '  case "$1" in\n'
        '    --verify) shift; sig="${1:-}"; data="${2:-}"; break ;;\n'
        "    *) shift ;;\n"
        "  esac\n"
        "done\n"
        '[[ -n "$sig" && -f "$sig" ]] || exit 1\n'
        '[[ -n "$data" && -f "$data" ]] || exit 1\n'
        "grep -q '^VALID-OFFLINE-GPG-SIG$' \"$sig\"\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _init_git_repo(repo_dir: Path) -> None:
    repo_dir.mkdir()
    subprocess.run(["git", "init", "-b", "main"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "config", "user.email", "test@example.invalid"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    subprocess.run(
        ["git", "config", "user.name", "Vault Test"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    (repo_dir / "README.md").write_text("adpbetty vault fixture\n", encoding="utf-8")
    subprocess.run(["git", "add", "README.md"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "initial commit"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )


def _build_bundle_fixture(tmp_path: Path, name: str = "valid") -> Path:
    source_repo = tmp_path / f"repo-{name}"
    _init_git_repo(source_repo)

    bundle_dir = tmp_path / f"export-{name}"
    bundle_dir.mkdir()
    bundle_name = "adpbetty-one-way-vault.bundle"
    sig_name = f"{bundle_name}.asc"
    prov_name = "PROVENANCE.json"

    bundle_path = bundle_dir / bundle_name
    sig_path = bundle_dir / sig_name
    prov_path = bundle_dir / prov_name

    subprocess.run(
        ["git", "-C", str(source_repo), "bundle", "create", str(bundle_path), "--all"],
        check=True,
        capture_output=True,
    )
    sig_path.write_text("VALID-OFFLINE-GPG-SIG\n", encoding="utf-8")

    provenance = {
        "schema": "adpbetty.bundle.provenance/v1",
        "created_utc": "20261220T193700Z",
        "repo_name": "adpbetty-one-way-vault",
        "license_spdx": "MIT OR Apache-2.0",
        "sign_mode": "gpg",
        "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
        "bundle_file": bundle_name,
        "bundle_sha256": _sha256_file(bundle_path),
        "signature_file": sig_name,
        "signature_sha256": _sha256_file(sig_path),
    }
    prov_path.write_text(json.dumps(provenance, indent=2) + "\n", encoding="utf-8")
    _write_manifest(bundle_dir, [bundle_name, sig_name, prov_name])
    return bundle_dir


def _build_ssh_bundle_fixture(tmp_path: Path) -> tuple[Path, Path, Path]:
    """Create a real SSHSIG-signed bundle export, allowed_signers file, and KRL."""
    source_repo = tmp_path / "repo-ssh"
    _init_git_repo(source_repo)

    keys_dir = tmp_path / "ssh-keys"
    keys_dir.mkdir()
    priv_key = keys_dir / "id_ed25519_vault"
    pub_key = keys_dir / "id_ed25519_vault.pub"

    subprocess.run(
        ["ssh-keygen", "-t", "ed25519", "-N", "", "-f", str(priv_key), "-C", "vault-test"],
        check=True,
        capture_output=True,
    )

    pub_line = pub_key.read_text(encoding="utf-8").strip()
    allowed_signers = keys_dir / "allowed_signers"
    allowed_signers.write_text(f"vault-signer {pub_line}\n", encoding="utf-8")

    krl_path = keys_dir / "revoked.krl"
    subprocess.run(
        ["ssh-keygen", "-k", "-f", str(krl_path), str(pub_key)],
        check=True,
        capture_output=True,
    )

    bundle_dir = tmp_path / "export-ssh"
    bundle_dir.mkdir()
    bundle_name = "adpbetty-one-way-vault.bundle"
    sig_name = f"{bundle_name}.sig"
    prov_name = "PROVENANCE.json"

    bundle_path = bundle_dir / bundle_name
    sig_path = bundle_dir / sig_name
    prov_path = bundle_dir / prov_name

    subprocess.run(
        ["git", "-C", str(source_repo), "bundle", "create", str(bundle_path), "--all"],
        check=True,
        capture_output=True,
    )
    subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "sign",
            "-n",
            "git-bundle",
            "-f",
            str(priv_key),
            str(bundle_path),
        ],
        check=True,
        capture_output=True,
    )
    assert sig_path.is_file(), f"Expected SSHSIG file at {sig_path}"

    provenance = {
        "schema": "adpbetty.bundle.provenance/v1",
        "created_utc": "20261220T193700Z",
        "repo_name": "adpbetty-one-way-vault",
        "license_spdx": "MIT OR Apache-2.0",
        "sign_mode": "ssh",
        "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
        "bundle_file": bundle_name,
        "bundle_sha256": _sha256_file(bundle_path),
        "signature_file": sig_name,
        "signature_sha256": _sha256_file(sig_path),
    }
    prov_path.write_text(json.dumps(provenance, indent=2) + "\n", encoding="utf-8")
    _write_manifest(bundle_dir, [bundle_name, sig_name, prov_name])
    return bundle_dir, allowed_signers, krl_path


def _run_verify(
    bundle_dir: Path,
    fake_bin: Path | None = None,
    extra_env: dict[str, str] | None = None,
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    if fake_bin is not None:
        env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    if extra_env:
        env.update(extra_env)
    return subprocess.run(
        ["bash", str(VERIFY_SCRIPT), str(bundle_dir)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


def test_verify_bundle_accepts_valid_fixture(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="valid")
    proc = _run_verify(bundle_dir, fake_bin=fake_bin)

    assert proc.returncode == 0, f"Expected pass, got stderr:\n{proc.stderr}"
    assert "VERIFIED OK:" in proc.stdout


def test_verify_bundle_rejects_tampered_manifest(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="tampered-manifest")
    manifest_path = bundle_dir / "MANIFEST.sha256"
    original = manifest_path.read_text(encoding="utf-8")
    first_digest, rest = original.split(" ", 1)
    flipped = ("0" if first_digest[0] != "0" else "1") + first_digest[1:]
    manifest_path.write_text(f"{flipped} {rest}", encoding="utf-8")

    proc = _run_verify(bundle_dir, fake_bin=fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "FAILED" in combined or "sha256sum" in combined or "FAIL:" in combined


def test_verify_bundle_rejects_mismatched_provenance(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="mismatched-provenance")
    prov_path = bundle_dir / "PROVENANCE.json"
    prov_data = json.loads(prov_path.read_text(encoding="utf-8"))
    prov_data["bundle_sha256"] = "f" * 64
    prov_path.write_text(json.dumps(prov_data, indent=2) + "\n", encoding="utf-8")

    _write_manifest(
        bundle_dir,
        [
            prov_data["bundle_file"],
            prov_data["signature_file"],
            "PROVENANCE.json",
        ],
    )

    proc = _run_verify(bundle_dir, fake_bin=fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Bundle SHA-256 mismatch" in combined or "FAIL:" in combined


@pytest.mark.parametrize(
    "owners",
    [
        ["re1Lucky365", "untrusted-org"],
        ["external-mirror"],
        ["adpbetty", "someone-else"],
    ],
)
def test_verify_bundle_rejects_unallowlisted_owner(tmp_path: Path, owners: list[str]):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    slug = "-".join(owners)
    bundle_dir = _build_bundle_fixture(tmp_path, name=f"owner-{slug}")
    prov_path = bundle_dir / "PROVENANCE.json"
    prov_data = json.loads(prov_path.read_text(encoding="utf-8"))
    prov_data["allowed_owners"] = owners
    prov_path.write_text(json.dumps(prov_data, indent=2) + "\n", encoding="utf-8")

    _write_manifest(
        bundle_dir,
        [
            prov_data["bundle_file"],
            prov_data["signature_file"],
            "PROVENANCE.json",
        ],
    )

    proc = _run_verify(bundle_dir, fake_bin=fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "outside allowlist" in combined or "FAIL:" in combined


def test_verify_bundle_ssh_accepts_trusted_key_and_rejects_revoked_krl(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None or shutil.which("ssh-keygen") is None:
        pytest.skip("git, sha256sum, and ssh-keygen are required")

    try:
        bundle_dir, allowed_signers, krl_path = _build_ssh_bundle_fixture(tmp_path)
    except subprocess.CalledProcessError as exc:
        pytest.skip(f"OpenSSH signing/KRL unsupported in this environment: {exc}")

    ok_proc = _run_verify(
        bundle_dir,
        extra_env={
            "SIGN_MODE": "ssh",
            "SSH_ALLOWED_SIGNERS": str(allowed_signers),
            "SSH_PRINCIPAL": "vault-signer",
        },
    )
    assert ok_proc.returncode == 0, f"Expected SSH verify pass, got:\n{ok_proc.stderr}"
    assert "VERIFIED OK:" in ok_proc.stdout

    revoked_proc = _run_verify(
        bundle_dir,
        extra_env={
            "SIGN_MODE": "ssh",
            "SSH_ALLOWED_SIGNERS": str(allowed_signers),
            "SSH_REVOCATION_LIST": str(krl_path),
            "SSH_PRINCIPAL": "vault-signer",
        },
    )
    assert revoked_proc.returncode != 0, "Expected revoked SSH key to fail verification"
from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"


def _sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def _write_manifest(bundle_dir: Path, names: list[str]) -> Path:
    lines = []
    for name in names:
        digest = _sha256_file(bundle_dir / name)
        lines.append(f"{digest}  {name}")
    manifest_path = bundle_dir / "MANIFEST.sha256"
    manifest_path.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest_path


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim that accepts valid detached signatures."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        "sig=\"\"\n"
        "data=\"\"\n"
        "while [[ $# -gt 0 ]]; do\n"
        "  case \"$1\" in\n"
        "    --verify) shift; sig=\"${1:-}\"; data=\"${2:-}\"; break ;;\n"
        "    *) shift ;;\n"
        "  esac\n"
        "done\n"
        "[[ -n \"$sig\" && -f \"$sig\" ]] || exit 1\n"
        "[[ -n \"$data\" && -f \"$data\" ]] || exit 1\n"
        "grep -q '^VALID-OFFLINE-GPG-SIG$' \"$sig\"\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _build_bundle_fixture(tmp_path: Path, name: str = "valid") -> Path:
    source_repo = tmp_path / f"repo-{name}"
    source_repo.mkdir()

    subprocess.run(["git", "init", "-b", "main"], cwd=source_repo, check=True, capture_output=True)
    subprocess.run(
        ["git", "config", "user.email", "test@example.invalid"],
        cwd=source_repo,
        check=True,
        capture_output=True,
    )
    subprocess.run(
        ["git", "config", "user.name", "Vault Test"],
        cwd=source_repo,
        check=True,
        capture_output=True,
    )
    (source_repo / "README.md").write_text("adpbetty vault fixture\n", encoding="utf-8")
    subprocess.run(["git", "add", "README.md"], cwd=source_repo, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "initial commit"],
        cwd=source_repo,
        check=True,
        capture_output=True,
    )

    bundle_dir = tmp_path / f"export-{name}"
    bundle_dir.mkdir()
    bundle_name = "adpbetty-one-way-vault.bundle"
    sig_name = f"{bundle_name}.asc"
    prov_name = "PROVENANCE.json"

    bundle_path = bundle_dir / bundle_name
    sig_path = bundle_dir / sig_name
    prov_path = bundle_dir / prov_name

    subprocess.run(
        ["git", "-C", str(source_repo), "bundle", "create", str(bundle_path), "--all"],
        check=True,
        capture_output=True,
    )
    sig_path.write_text("VALID-OFFLINE-GPG-SIG\n", encoding="utf-8")

    provenance = {
        "schema": "adpbetty.bundle.provenance/v1",
        "created_utc": "20261220T193700Z",
        "repo_name": "adpbetty-one-way-vault",
        "license_spdx": "MIT OR Apache-2.0",
        "sign_mode": "gpg",
        "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
        "bundle_file": bundle_name,
        "bundle_sha256": _sha256_file(bundle_path),
        "signature_file": sig_name,
        "signature_sha256": _sha256_file(sig_path),
    }
    prov_path.write_text(json.dumps(provenance, indent=2) + "\n", encoding="utf-8")
    _write_manifest(bundle_dir, [bundle_name, sig_name, prov_name])
    return bundle_dir


def _run_verify(bundle_dir: Path, fake_bin: Path) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    return subprocess.run(
        ["bash", str(VERIFY_SCRIPT), str(bundle_dir)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


def test_verify_bundle_accepts_valid_fixture(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="valid")
    proc = _run_verify(bundle_dir, fake_bin)

    assert proc.returncode == 0, f"Expected pass, got stderr:\n{proc.stderr}"
    assert "VERIFIED OK:" in proc.stdout


def test_verify_bundle_rejects_tampered_manifest(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="tampered-manifest")
    manifest_path = bundle_dir / "MANIFEST.sha256"
    original = manifest_path.read_text(encoding="utf-8")
    first_digest, rest = original.split(" ", 1)
    flipped = ("0" if first_digest[0] != "0" else "1") + first_digest[1:]
    manifest_path.write_text(f"{flipped} {rest}", encoding="utf-8")

    proc = _run_verify(bundle_dir, fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "FAILED" in combined or "sha256sum" in combined or "FAIL:" in combined


def test_verify_bundle_rejects_mismatched_provenance(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="mismatched-provenance")
    prov_path = bundle_dir / "PROVENANCE.json"
    prov_data = json.loads(prov_path.read_text(encoding="utf-8"))
    prov_data["bundle_sha256"] = "f" * 64
    prov_path.write_text(json.dumps(prov_data, indent=2) + "\n", encoding="utf-8")

    _write_manifest(
        bundle_dir,
        [
            prov_data["bundle_file"],
            prov_data["signature_file"],
            "PROVENANCE.json",
        ],
    )

    proc = _run_verify(bundle_dir, fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Bundle SHA-256 mismatch" in combined or "FAIL:" in combined


@pytest.mark.parametrize(
    "owners",
    [
        ["re1Lucky365", "untrusted-org"],
        ["external-mirror"],
        ["adpbetty", "someone-else"],
    ],
)
def test_verify_bundle_rejects_unallowlisted_owner(tmp_path: Path, owners: list[str]):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    slug = "-".join(owners)
    bundle_dir = _build_bundle_fixture(tmp_path, name=f"owner-{slug}")
    prov_path = bundle_dir / "PROVENANCE.json"
    prov_data = json.loads(prov_path.read_text(encoding="utf-8"))
    prov_data["allowed_owners"] = owners
    prov_path.write_text(json.dumps(prov_data, indent=2) + "\n", encoding="utf-8")

    _write_manifest(
        bundle_dir,
        [
            prov_data["bundle_file"],
            prov_data["signature_file"],
            "PROVENANCE.json",
        ],
    )

    proc = _run_verify(bundle_dir, fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "outside allowlist" in combined or "FAIL:" in combined
from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"


def _sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def _write_manifest(bundle_dir: Path, names: list[str]) -> Path:
    lines = []
    for name in names:
        digest = _sha256_file(bundle_dir / name)
        lines.append(f"{digest}  {name}")
    manifest_path = bundle_dir / "MANIFEST.sha256"
    manifest_path.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest_path


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim that accepts valid detached signatures."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        "sig=\"\"\n"
        "data=\"\"\n"
        "while [[ $# -gt 0 ]]; do\n"
        "  case \"$1\" in\n"
        "    --verify) shift; sig=\"${1:-}\"; data=\"${2:-}\"; break ;;\n"
        "    *) shift ;;\n"
        "  esac\n"
        "done\n"
        "[[ -n \"$sig\" && -f \"$sig\" ]] || exit 1\n"
        "[[ -n \"$data\" && -f \"$data\" ]] || exit 1\n"
        "grep -q '^VALID-OFFLINE-GPG-SIG$' \"$sig\"\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _build_bundle_fixture(tmp_path: Path, name: str = "valid") -> Path:
    source_repo = tmp_path / f"repo-{name}"
    source_repo.mkdir()

    subprocess.run(["git", "init", "-b", "main"], cwd=source_repo, check=True, capture_output=True)
    subprocess.run(
        ["git", "config", "user.email", "test@example.invalid"],
        cwd=source_repo,
        check=True,
        capture_output=True,
    )
    subprocess.run(
        ["git", "config", "user.name", "Vault Test"],
        cwd=source_repo,
        check=True,
        capture_output=True,
    )
    (source_repo / "README.md").write_text("adpbetty vault fixture\n", encoding="utf-8")
    subprocess.run(["git", "add", "README.md"], cwd=source_repo, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "initial commit"],
        cwd=source_repo,
        check=True,
        capture_output=True,
    )

    bundle_dir = tmp_path / f"export-{name}"
    bundle_dir.mkdir()
    bundle_name = "adpbetty-one-way-vault.bundle"
    sig_name = f"{bundle_name}.asc"
    prov_name = "PROVENANCE.json"

    bundle_path = bundle_dir / bundle_name
    sig_path = bundle_dir / sig_name
    prov_path = bundle_dir / prov_name

    subprocess.run(
        ["git", "-C", str(source_repo), "bundle", "create", str(bundle_path), "--all"],
        check=True,
        capture_output=True,
    )
    sig_path.write_text("VALID-OFFLINE-GPG-SIG\n", encoding="utf-8")

    provenance = {
        "schema": "adpbetty.bundle.provenance/v1",
        "created_utc": "20261220T193700Z",
        "repo_name": "adpbetty-one-way-vault",
        "license_spdx": "MIT OR Apache-2.0",
        "sign_mode": "gpg",
        "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
        "bundle_file": bundle_name,
        "bundle_sha256": _sha256_file(bundle_path),
        "signature_file": sig_name,
        "signature_sha256": _sha256_file(sig_path),
    }
    prov_path.write_text(json.dumps(provenance, indent=2) + "\n", encoding="utf-8")
    _write_manifest(bundle_dir, [bundle_name, sig_name, prov_name])
    return bundle_dir


def _run_verify(bundle_dir: Path, fake_bin: Path) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    return subprocess.run(
        ["bash", str(VERIFY_SCRIPT), str(bundle_dir)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


def test_verify_bundle_accepts_valid_fixture(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="valid")
    proc = _run_verify(bundle_dir, fake_bin)

    assert proc.returncode == 0, f"Expected pass, got stderr:\n{proc.stderr}"
    assert "VERIFIED OK:" in proc.stdout


def test_verify_bundle_rejects_tampered_manifest(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="tampered-manifest")
    manifest_path = bundle_dir / "MANIFEST.sha256"
    original = manifest_path.read_text(encoding="utf-8")
    first_digest, rest = original.split(" ", 1)
    flipped = ("0" if first_digest[0] != "0" else "1") + first_digest[1:]
    manifest_path.write_text(f"{flipped} {rest}", encoding="utf-8")

    proc = _run_verify(bundle_dir, fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "FAILED" in combined or "sha256sum" in combined or "FAIL:" in combined


def test_verify_bundle_rejects_mismatched_provenance(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="mismatched-provenance")
    prov_path = bundle_dir / "PROVENANCE.json"
    prov_data = json.loads(prov_path.read_text(encoding="utf-8"))
    prov_data["bundle_sha256"] = "f" * 64
    prov_path.write_text(json.dumps(prov_data, indent=2) + "\n", encoding="utf-8")

    # Re-seal MANIFEST.sha256 so the test isolates provenance mismatch rather than manifest drift
    _write_manifest(
        bundle_dir,
        [
            prov_data["bundle_file"],
            prov_data["signature_file"],
            "PROVENANCE.json",
        ],
    )

    proc = _run_verify(bundle_dir, fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Bundle SHA-256 mismatch" in combined or "FAIL:" in combined
chmod 0750 scripts/verify_bundle.sh

# GPG-signed bundle export
./scripts/verify_bundle.sh ./bundle-exports/adpbetty-one-way-vault-20261220T190000Z

# SSHSIG-signed bundle export with optional revocation list (KRL)
SSH_ALLOWED_SIGNERS=~/.ssh/allowed_signers \
SSH_REVOCATION_LIST=~/.ssh/revoked_keys \
./scripts/verify_bundle.sh ./bundle-exports/adpbetty-one-way-vault-20261220T190000Z
#!/usr/bin/env bash
# Standalone offline verifier for sealed Git bundle export directories.
# Validates MANIFEST.sha256, PROVENANCE.json, GPG or SSHSIG signatures,
# and git bundle integrity without touching any remote.
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

BUNDLE_DIR="${1:-}"
[[ -n "$BUNDLE_DIR" ]] || {
    echo "Usage: $0 <bundle-export-dir>" >&2
    exit 2
}

# Optional verification overrides
SIGN_MODE="${SIGN_MODE:-}"                        # auto | gpg | ssh
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"
SSH_REVOCATION_LIST="${SSH_REVOCATION_LIST:-}"
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"
SSH_PRINCIPAL="${SSH_PRINCIPAL:-*}"
EXPECTED_LICENSE="${EXPECTED_LICENSE:-MIT OR Apache-2.0}"
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

die() { echo "FAIL: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

require_cmd sha256sum
require_cmd git
require_cmd python3

reject_symlink "$BUNDLE_DIR"
[[ -d "$BUNDLE_DIR" ]] || die "Bundle directory does not exist: $BUNDLE_DIR"

MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

for req in "$MANIFEST_FILE" "$PROVENANCE_FILE"; do
    reject_symlink "$req"
    [[ -f "$req" ]] || die "Missing required artifact: $req"
done

# --- 1. Parse & Validate PROVENANCE.json ---
info "Validating PROVENANCE.json schema and ownership metadata"
PROVENANCE_META="$(
    python3 - "$PROVENANCE_FILE" "$EXPECTED_LICENSE" "${ALLOWED_OWNERS[@]}" <<'PY'
import json
import sys

prov_path, expected_license, *allowed_owners = sys.argv[1:]
allowed_set = set(allowed_owners)

with open(prov_path, "r", encoding="utf-8") as f:
    data = json.load(f)

if not isinstance(data, dict):
    raise SystemExit("PROVENANCE.json must be a JSON object")

if data.get("schema") != "adpbetty.bundle.provenance/v1":
    raise SystemExit(f"Unexpected provenance schema: {data.get('schema')!r}")

if data.get("license_spdx") != expected_license:
    raise SystemExit(
        f"License mismatch: expected {expected_license!r}, got {data.get('license_spdx')!r}"
    )

sign_mode = data.get("sign_mode")
if sign_mode not in ("gpg", "ssh"):
    raise SystemExit(f"Invalid sign_mode in PROVENANCE.json: {sign_mode!r}")

owners = data.get("allowed_owners")
if not isinstance(owners, list) or not owners or not all(isinstance(o, str) for o in owners):
    raise SystemExit("allowed_owners must be a non-empty list of strings")

outside = sorted(set(owners) - allowed_set)
if outside:
    raise SystemExit(f"Provenance lists owners outside allowlist: {outside}")

for key in ("bundle_file", "bundle_sha256", "signature_file", "signature_sha256"):
    val = data.get(key)
    if not isinstance(val, str) or not val or "/" in val or "\\" in val:
        raise SystemExit(f"Invalid or unsafe filename/digest in {key}: {val!r}")

print(
    "\t".join([
        sign_mode,
        data["bundle_file"],
        data["bundle_sha256"].lower(),
        data["signature_file"],
        data["signature_sha256"].lower(),
    ])
)
PY
)"

IFS=$'\t' read -r PROV_SIGN_MODE BUNDLE_NAME PROV_BUNDLE_SHA SIG_NAME PROV_SIG_SHA <<< "$PROVENANCE_META"

MODE="${SIGN_MODE:-$PROV_SIGN_MODE}"
[[ "$MODE" == "$PROV_SIGN_MODE" ]] || die "SIGN_MODE ($MODE) disagrees with PROVENANCE.json ($PROV_SIGN_MODE)"

BUNDLE_FILE="${BUNDLE_DIR}/${BUNDLE_NAME}"
SIG_FILE="${BUNDLE_DIR}/${SIG_NAME}"
PROV_NAME="$(basename "$PROVENANCE_FILE")"

for art in "$BUNDLE_FILE" "$SIG_FILE"; do
    reject_symlink "$art"
    [[ -f "$art" ]] || die "Missing referenced artifact: $art"
done

# --- 2. Verify MANIFEST.sha256 Covers All Artifacts ---
info "Verifying MANIFEST.sha256 coverage and checksums"
python3 - "$MANIFEST_FILE" "$BUNDLE_NAME" "$SIG_NAME" "$PROV_NAME" <<'PY'
import sys

manifest_path, *required = sys.argv[1:]
seen = set()

with open(manifest_path, "r", encoding="utf-8") as f:
    for line in f:
        line = line.rstrip("\r\n")
        if not line:
            continue
        parts = line.split("  ", 1)
        if len(parts) != 2:
            parts = line.split(" *", 1)
        if len(parts) != 2:
            raise SystemExit(f"Malformed manifest line: {line!r}")
        digest, fname = parts
        if len(digest) != 64 or any(c not in "0123456789abcdefABCDEF" for c in digest):
            raise SystemExit(f"Invalid SHA-256 digest for {fname}: {digest}")
        seen.add(fname)

missing = [name for name in required if name not in seen]
if missing:
    raise SystemExit(f"MANIFEST.sha256 missing required entries: {missing}")
PY

(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "MANIFEST.sha256"
)

# --- 3. Cross-Check PROVENANCE.json Digests Against Actual Files ---
info "Cross-checking PROVENANCE.json digests"
ACTUAL_BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print tolower($1)}')"
ACTUAL_SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print tolower($1)}')"

[[ "$ACTUAL_BUNDLE_SHA" == "$PROV_BUNDLE_SHA" ]] \
    || die "Bundle SHA-256 mismatch (provenance=${PROV_BUNDLE_SHA}, actual=${ACTUAL_BUNDLE_SHA})"
[[ "$ACTUAL_SIG_SHA" == "$PROV_SIG_SHA" ]] \
    || die "Signature SHA-256 mismatch (provenance=${PROV_SIG_SHA}, actual=${ACTUAL_SIG_SHA})"

# --- 4. Verify Cryptographic Signature (GPG or SSHSIG) ---
if [[ "$MODE" == "gpg" ]]; then
    require_cmd gpg
    info "Verifying GPG detached signature: $SIG_NAME"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
elif [[ "$MODE" == "ssh" ]]; then
    require_cmd ssh-keygen
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required for SSHSIG verification"
    reject_symlink "$SSH_ALLOWED_SIGNERS"
    [[ -f "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS not found: $SSH_ALLOWED_SIGNERS"

    SSH_ARGS=(-Y verify -f "$SSH_ALLOWED_SIGNERS" -I "$SSH_PRINCIPAL" -n "$SSH_NAMESPACE" -s "$SIG_FILE")
    if [[ -n "$SSH_REVOCATION_LIST" ]]; then
        reject_symlink "$SSH_REVOCATION_LIST"
        [[ -f "$SSH_REVOCATION_LIST" ]] || die "SSH_REVOCATION_LIST not found: $SSH_REVOCATION_LIST"
        SSH_ARGS+=(-r "$SSH_REVOCATION_LIST")
    fi

    info "Verifying SSHSIG signature: $SIG_NAME"
    ssh-keygen "${SSH_ARGS[@]}" < "$BUNDLE_FILE"
else
    die "Unsupported verification mode: $MODE"
fi

# --- 5. Verify Git Bundle Integrity ---
info "Verifying Git bundle integrity: $BUNDLE_NAME"
git bundle verify "$BUNDLE_FILE"

info "VERIFIED OK: $BUNDLE_DIR (mode=${MODE}, sha256=${ACTUAL_BUNDLE_SHA:0:12}...)"
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_workflow_ordering.py
Draft a shell script that creates a signed git bundle with a SHA-256 manifest and verifies it before importing into my owned GitHub mirror repositories.
#!/usr/bin/env bash
# Create, sign, hash-manifest, verify, and mirror a Git bundle
# strictly to owned GitHub accounts (re1Lucky365, adpsnake7-beep, adpbetty).
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
SIG_FILE="${BUNDLE_FILE}.asc"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"

# Optional GPG key fingerprint (leave empty to use default signing key)
GPG_KEY_ID="${GPG_KEY_ID:-}"

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Override via env, e.g.:
#   MIRROR_TARGETS="git@github.com:re1Lucky365/my-repo.git git@github.com:adpbetty/my-repo.git"
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"   # 1 = verify only, 0 = actually push to mirrors

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }

require_cmd() {
    command -v "$1" >/dev/null 2>&1 || die "Required command not found: $1"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        if [[ "$owner" == "$allowed" ]]; then
            return 0
        fi
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

# --- Preflight ---
require_cmd git
require_cmd gpg
require_cmd sha256sum

[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. GPG-Sign the Bundle ---
info "Signing bundle with GPG"
GPG_ARGS=(--armor --detach-sign --output "$SIG_FILE")
if [[ -n "$GPG_KEY_ID" ]]; then
    GPG_ARGS+=(--local-user "$GPG_KEY_ID")
fi
gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"

# --- 3. Write Read-Only MANIFEST.sha256 ---
info "Generating MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum "$(basename "$BUNDLE_FILE")" "$(basename "$SIG_FILE")" > "$(basename "$MANIFEST_FILE")"
)

chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

info "Verifying GPG detached signature"
gpg --verify "$SIG_FILE" "$BUNDLE_FILE"

info "Verifying Git bundle integrity and prerequisites"
git -C "$SOURCE_REPO" bundle verify "$BUNDLE_FILE"

info "Bundle sealed and verified at: $BUNDLE_DIR"

# --- 5. Import into Owned GitHub Mirrors ---
if [[ -z "$MIRROR_TARGETS" ]]; then
    info "No MIRROR_TARGETS set; skipping mirror import."
    exit 0
fi

# Validate every target against the allowlist before pushing any
read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] Would push verified bundle to: $target"
    else
        info "Pushing verified bundle to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    fi
done

info "Done."
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
git@github.com
mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Yes everything 
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Let's find all and fix everything and make it better and more powerful and sophisticated and secure and clean and honest and fair and just and lawful and equal and lawful and safe and secure and protected legally worldwide for all
# 1. Offline pytest suite (workflow ordering, master pipeline, quarantine bundle)
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py

# 2. Create, sign, hash, and verify bundle locally
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh

# 3. Dry run against owned GitHub accounts
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh

# 4. Push only after dry run passes
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh
#!/usr/bin/env bash
# Hardened Git bundle export, signing (GPG or SSHSIG), SHA-256 sealing,
# verification, and allowlisted mirroring for owned accounts:
#   re1Lucky365, adpsnake7-beep, adpbetty
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

# Signing mode: "gpg" (default) or "ssh" (SSHSIG via ssh-keygen)
SIGN_MODE="${SIGN_MODE:-gpg}"
GPG_KEY_ID="${GPG_KEY_ID:-}"
SSH_SIGNING_KEY="${SSH_SIGNING_KEY:-}"          # Path to private key for signing
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"  # Path to allowed_signers for verify
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"

case "$SIGN_MODE" in
    gpg) SIG_FILE="${BUNDLE_FILE}.asc" ;;
    ssh) SIG_FILE="${BUNDLE_FILE}.sig" ;;
    *)   echo "ERROR: Unsupported SIGN_MODE: $SIGN_MODE" >&2; exit 1 ;;
esac

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Space-separated GitHub SSH or HTTPS .git URLs belonging to ALLOWED_OWNERS
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"         # 1 = verify only, 0 = push
PUSH_MODE="${PUSH_MODE:-safe}"    # "safe" (branches + tags) or "mirror" (destructive full mirror)

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        [[ "$owner" == "$allowed" ]] && return 0
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

json_escape() {
    local s="$1"
    s="${s//\\/\\\\}"
    s="${s//\"/\\\"}"
    printf '%s' "$s"
}

# --- Preflight ---
require_cmd git
require_cmd sha256sum
[[ "$SIGN_MODE" == "gpg" ]] && require_cmd gpg
[[ "$SIGN_MODE" == "ssh" ]] && require_cmd ssh-keygen

reject_symlink "$SOURCE_REPO"
reject_symlink "$OUT_ROOT"
[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle (--all) from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. Sign Bundle ---
if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Signing bundle with GPG (detached ASCII armor)"
    GPG_ARGS=(--batch --yes --armor --detach-sign --output "$SIG_FILE")
    [[ -n "$GPG_KEY_ID" ]] && GPG_ARGS+=(--local-user "$GPG_KEY_ID")
    gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"
else
    [[ -n "$SSH_SIGNING_KEY" ]] || die "SSH_SIGNING_KEY is required when SIGN_MODE=ssh"
    info "Signing bundle with SSHSIG"
    ssh-keygen -Y sign -n "$SSH_NAMESPACE" -f "$SSH_SIGNING_KEY" "$BUNDLE_FILE"
    [[ -f "${BUNDLE_FILE}.sig" ]] || die "Expected SSH signature ${BUNDLE_FILE}.sig"
fi

# --- 3. Compute Digests & Write Provenance + Manifest ---
BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print $1}')"
SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print $1}')"

cat > "$PROVENANCE_FILE" <<EOF
{
  "schema": "adpbetty.bundle.provenance/v1",
  "created_utc": "$(json_escape "$TIMESTAMP")",
  "repo_name": "$(json_escape "$REPO_NAME")",
  "license_spdx": "MIT OR Apache-2.0",
  "sign_mode": "$(json_escape "$SIGN_MODE")",
  "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "bundle_file": "$(json_escape "$(basename "$BUNDLE_FILE")")",
  "bundle_sha256": "$BUNDLE_SHA",
  "signature_file": "$(json_escape "$(basename "$SIG_FILE")")",
  "signature_sha256": "$SIG_SHA"
}
EOF

(
    cd "$BUNDLE_DIR"
    sha256sum \
        "$(basename "$BUNDLE_FILE")" \
        "$(basename "$SIG_FILE")" \
        "$(basename "$PROVENANCE_FILE")" \
        > "$(basename "$MANIFEST_FILE")"
)

# Lock artifacts read-only (0440) and directory (0550)
chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$PROVENANCE_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Verifying GPG detached signature"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
else
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required to verify SIGN_MODE=ssh"
    info "Verifying SSHSIG signature"
    ssh-keygen -Y verify -f "$SSH_ALLOWED_SIGNERS" -I "*" -n "$SSH_NAMESPACE" -s "$SIG_FILE" < "$BUNDLE_FILE"
fi

info "Verifying Git bundle integrity"
git bundle verify "$BUNDLE_FILE"

info "Sealed and verified bundle at: $BUNDLE_DIR"

# --- 5. Import into Allowlisted Owned Mirrors ---
[[ -n "$MIRROR_TARGETS" ]] || { info "No MIRROR_TARGETS set; stopping after verification."; exit 0; }

read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] (PUSH_MODE=${PUSH_MODE}) Would push verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" show-ref --heads --tags | head -n 20
    elif [[ "$PUSH_MODE" == "mirror" ]]; then
        info "Mirroring (destructive) verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    else
        info "Pushing branches and tags to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --prune "$target" 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
    fi
done

info "Mirror workflow complete."
#!/usr/bin/env bash
# Hardened Git bundle export, signing (GPG or SSHSIG), SHA-256 sealing,
# verification, and allowlisted mirroring for owned accounts:
#   re1Lucky365, adpsnake7-beep, adpbetty
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

# Signing mode: "gpg" (default) or "ssh" (SSHSIG via ssh-keygen)
SIGN_MODE="${SIGN_MODE:-gpg}"
GPG_KEY_ID="${GPG_KEY_ID:-}"
SSH_SIGNING_KEY="${SSH_SIGNING_KEY:-}"          # Path to private key for signing
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"  # Path to allowed_signers for verify
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"

case "$SIGN_MODE" in
    gpg) SIG_FILE="${BUNDLE_FILE}.asc" ;;
    ssh) SIG_FILE="${BUNDLE_FILE}.sig" ;;
    *)   echo "ERROR: Unsupported SIGN_MODE: $SIGN_MODE" >&2; exit 1 ;;
esac

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Space-separated GitHub SSH or HTTPS .git URLs belonging to ALLOWED_OWNERS
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"         # 1 = verify only, 0 = push
PUSH_MODE="${PUSH_MODE:-safe}"    # "safe" (branches + tags) or "mirror" (destructive full mirror)

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        [[ "$owner" == "$allowed" ]] && return 0
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

json_escape() {
    local s="$1"
    s="${s//\\/\\\\}"
    s="${s//\"/\\\"}"
    printf '%s' "$s"
}

# --- Preflight ---
require_cmd git
require_cmd sha256sum
[[ "$SIGN_MODE" == "gpg" ]] && require_cmd gpg
[[ "$SIGN_MODE" == "ssh" ]] && require_cmd ssh-keygen

reject_symlink "$SOURCE_REPO"
reject_symlink "$OUT_ROOT"
[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle (--all) from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. Sign Bundle ---
if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Signing bundle with GPG (detached ASCII armor)"
    GPG_ARGS=(--batch --yes --armor --detach-sign --output "$SIG_FILE")
    [[ -n "$GPG_KEY_ID" ]] && GPG_ARGS+=(--local-user "$GPG_KEY_ID")
    gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"
else
    [[ -n "$SSH_SIGNING_KEY" ]] || die "SSH_SIGNING_KEY is required when SIGN_MODE=ssh"
    info "Signing bundle with SSHSIG"
    ssh-keygen -Y sign -n "$SSH_NAMESPACE" -f "$SSH_SIGNING_KEY" "$BUNDLE_FILE"
    [[ -f "${BUNDLE_FILE}.sig" ]] || die "Expected SSH signature ${BUNDLE_FILE}.sig"
fi

# --- 3. Compute Digests & Write Provenance + Manifest ---
BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print $1}')"
SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print $1}')"

cat > "$PROVENANCE_FILE" <<EOF
{
  "schema": "adpbetty.bundle.provenance/v1",
  "created_utc": "$(json_escape "$TIMESTAMP")",
  "repo_name": "$(json_escape "$REPO_NAME")",
  "license_spdx": "MIT OR Apache-2.0",
  "sign_mode": "$(json_escape "$SIGN_MODE")",
  "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "bundle_file": "$(json_escape "$(basename "$BUNDLE_FILE")")",
  "bundle_sha256": "$BUNDLE_SHA",
  "signature_file": "$(json_escape "$(basename "$SIG_FILE")")",
  "signature_sha256": "$SIG_SHA"
}
EOF

(
    cd "$BUNDLE_DIR"
    sha256sum \
        "$(basename "$BUNDLE_FILE")" \
        "$(basename "$SIG_FILE")" \
        "$(basename "$PROVENANCE_FILE")" \
        > "$(basename "$MANIFEST_FILE")"
)

# Lock artifacts read-only (0440) and directory (0550)
chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$PROVENANCE_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Verifying GPG detached signature"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
else
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required to verify SIGN_MODE=ssh"
    info "Verifying SSHSIG signature"
    ssh-keygen -Y verify -f "$SSH_ALLOWED_SIGNERS" -I "*" -n "$SSH_NAMESPACE" -s "$SIG_FILE" < "$BUNDLE_FILE"
fi

info "Verifying Git bundle integrity"
git bundle verify "$BUNDLE_FILE"

info "Sealed and verified bundle at: $BUNDLE_DIR"

# --- 5. Import into Allowlisted Owned Mirrors ---
[[ -n "$MIRROR_TARGETS" ]] || { info "No MIRROR_TARGETS set; stopping after verification."; exit 0; }

read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] (PUSH_MODE=${PUSH_MODE}) Would push verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" show-ref --heads --tags | head -n 20
    elif [[ "$PUSH_MODE" == "mirror" ]]; then
        info "Mirroring (destructive) verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    else
        info "Pushing branches and tags to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --prune "$target" 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
    fi
done

info "Mirror workflow complete."
# 1. Offline pytest suite (workflow ordering, master pipeline, quarantine bundle)
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py

# 2. Create, sign, hash, and verify bundle locally
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh

# 3. Dry run against owned GitHub accounts
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh

# 4. Push only after dry run passes
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_workflow_ordering.py
Draft a shell script that creates a signed git bundle with a SHA-256 manifest and verifies it before importing into my owned GitHub mirror repositories.
#!/usr/bin/env bash
# Create, sign, hash-manifest, verify, and mirror a Git bundle
# strictly to owned GitHub accounts (re1Lucky365, adpsnake7-beep, adpbetty).
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
SIG_FILE="${BUNDLE_FILE}.asc"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"

# Optional GPG key fingerprint (leave empty to use default signing key)
GPG_KEY_ID="${GPG_KEY_ID:-}"

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Override via env, e.g.:
#   MIRROR_TARGETS="git@github.com:re1Lucky365/my-repo.git git@github.com:adpbetty/my-repo.git"
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"   # 1 = verify only, 0 = actually push to mirrors

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }

require_cmd() {
    command -v "$1" >/dev/null 2>&1 || die "Required command not found: $1"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        if [[ "$owner" == "$allowed" ]]; then
            return 0
        fi
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

# --- Preflight ---
require_cmd git
require_cmd gpg
require_cmd sha256sum

[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. GPG-Sign the Bundle ---
info "Signing bundle with GPG"
GPG_ARGS=(--armor --detach-sign --output "$SIG_FILE")
if [[ -n "$GPG_KEY_ID" ]]; then
    GPG_ARGS+=(--local-user "$GPG_KEY_ID")
fi
gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"

# --- 3. Write Read-Only MANIFEST.sha256 ---
info "Generating MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum "$(basename "$BUNDLE_FILE")" "$(basename "$SIG_FILE")" > "$(basename "$MANIFEST_FILE")"
)

chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

info "Verifying GPG detached signature"
gpg --verify "$SIG_FILE" "$BUNDLE_FILE"

info "Verifying Git bundle integrity and prerequisites"
git -C "$SOURCE_REPO" bundle verify "$BUNDLE_FILE"

info "Bundle sealed and verified at: $BUNDLE_DIR"

# --- 5. Import into Owned GitHub Mirrors ---
if [[ -z "$MIRROR_TARGETS" ]]; then
    info "No MIRROR_TARGETS set; skipping mirror import."
    exit 0
fi

# Validate every target against the allowlist before pushing any
read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] Would push verified bundle to: $target"
    else
        info "Pushing verified bundle to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    fi
done

info "Done."
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
git@github.com
mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Yes everything 
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Let's find all and fix everything and make it better and more powerful and sophisticated and secure and clean and honest and fair and just and lawful and equal and lawful and safe and secure and protected legally worldwide for allMIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh

<div align="center"><p>
    <img height="200" src="misc/valk.png" alt="Valk programming language">
</p></div>

# The Valk Programming Language

[Website](https://valk-lang.dev) | [Documentation](https://valk-lang.dev/docs) | [Discord](https://discord.gg/Dc75MPKUv9) | [Packages](https://vpkg.dev) | [vman](https://github.com/valk-lang/vman)

Valk is a programming language aimed to be fast & simple at the same time. The simplicity of Go with the performance of Rust. We aim to be a feature rich language with a large standard library.

**Features**: Stateful GC, Coroutines, Non-blocking IO, No undefined behaviour, Package management, Generics, Traits, Closures, Fast compile times, Cross compiling, Optional manual memory management, Integrate c libraries, and more...

Language performance: [benchmarks](#benchmarks) | [Nr.1 on http-arena](https://http-arena.com/board/overall/#rescale=1&type=emerging,experimental,flagship)

Extensions: [vscode](https://marketplace.visualstudio.com/items?itemName=valk-lang.valk) | [zed](https://github.com/valk-lang/zed-valk) | [vim](https://github.com/valk-lang/valk-vim)

## Install

Linux / MacOS / WSL

```
curl -sSL https://valk-lang.dev/install.sh | bash
```

Windows (powershell)

```
irm https://valk-lang.dev/install.ps1 | iex
```


## Basic example

```rust
// main.valk
fn main() {
    println("Hello Valk! 🎉")
}
```

```sh
valk build main.valk -o ./main
./main
# Or to quickly build & run a script:
# valk run main.valk
```

## Project stage

<picture>
    <img src="https://raw.githubusercontent.com/valk-lang/valk/main/misc/roadmap.png">
</picture>

## Build from source (Linux / macOS / WSL)

valk/vman: `curl -sSL https://valk-lang.dev/install.sh | bash`

The compiler embeds LLVM 22 and uses it to generate object files.

Ubuntu / Debian: `sudo apt-get install lld`

```bash
git clone https://github.com/valk-lang/valk.git
cd valk
vman use
make toolchains
make
# optional: ./valk make test
```

`./valk ls` lists what the project declares: `test`, the test suites, `docs`,
`install` and `uninstall`.

## Supported platforms

| OS | Linux | Macos | Windows |
|--|--|--|--|
| x64 | ✅ | ✅ | ✅ |
| arm64 | ✅ | ✅ | ❌ |

✅️ = Available & passes tests | ❌️ = Not available right now

## Benchmarks

Valk 0.8.7, Go 1.27.1, Rust 1.97.1 on an AMD Ryzen 5 7600X (6 cores, 12 threads). Median of 3 runs after one warm-up, memory is peak RSS.

| Benchmark | Input | Valk time / memory | Go time / memory | Rust time / memory |
|---|---:|---:|---:|---:|
| binary-tree | 19 | 0.300s (52.4 MB) | 1.280s (56.5 MB) | 2.440s (66.3 MB) |
| binary-tree-multi | 19 | 0.110s (77.0 MB) | 0.470s (87.5 MB) | 0.640s (66.4 MB) |
| json | 2000000 | 0.280s (7.9 MB) | 2.110s (11.5 MB) | 0.430s (2.5 MB) |
| json-serde | sample, 50000 | 0.210s (167.7 MB) | 0.380s (218.2 MB) | 0.220s (119.4 MB) |
| lru | 1000, 11000000 | 0.310s (4.2 MB) | 0.750s (5.5 MB) | 0.450s (2.6 MB) |
| merkletrees | 18 | 0.280s (60.5 MB) | 1.120s (72.5 MB) | 1.560s (66.3 MB) |
| nsieve | 13 | 0.690s (82.3 MB) | 0.820s (142.3 MB) | 0.740s (80.5 MB) |
| spectral-norm | 5500 | 1.090s (2.5 MB) | 1.100s (5.6 MB) | 1.070s (2.6 MB) |
| spectral-norm-multi | 8000, 4 workers | 0.620s (9.2 MB) | 0.620s (9.7 MB) | 0.630s (2.8 MB) |

Code: [Link](examples/bench)

---

### GC benchmarks

Valk 0.8.7, Go 1.27.1, LDC 1.43.0, .NET 10.0.112. Median of 3 runs.

| Scenario | Valk | Go | D | C# |
|---|---:|---:|---:|---:|
| short-lived alloc | 8 ms | 74 ms | 131 ms | 72 ms |
| stable-heap forced collects | 0 ms | 4144 ms | 1546 ms | 2843 ms |
| build long-lived chain | 46 ms | 72 ms | 129 ms | 205 ms |
| free long-lived chain | 25 ms | 52 ms | 6 ms | 13 ms |
| mutate live links | 9 ms | 7 ms | 12 ms | 13 ms |
| short-lived churn with large live set | 3 ms | 73 ms | 88 ms | 46 ms |
| tree churn | 29 ms | 123 ms | 249 ms | 119 ms |

Code: [Link](examples/bench/gc)

This benchmark runs different kinds of memory structures/lifetimes and 
looks how it affects the garbage collector.

The force collect benchmark is unrealistic but does reveal a factual difference
in overhead of the garbage collectors. As valk only needs to process modified
memory our GC has no problem with this.

---

### HTTP server benchmark

HTTP hello world. Higher requests per second is better. Every server uses all 12 hardware
threads (its default); wrk runs on the same machine with 8 threads, 900 connections and 16
pipelined requests. Median of 3 runs of 5 seconds.

| Language | Library | Requests per second |
|---|---|---:|
| Valk 0.7.11 | http | 10,215,940 |
| Rust 1.97.1 | hyper 1.11 on tokio 1.53 | 8,474,162 |
| Go 1.27.1 | fasthttp 1.73 | 6,034,080 |

Code: [Link](examples/bench/http)

## Why Valk over Rust, Go, Zig?

The main goal of Valk is that it's simple to write but it runs lightning fast. We dont want to manage memory or lifetimes. Developers already have to solve complex problems, we dont need to add more complexity on top of it.

So why not Go? It is a great language, Valk is just an alternative. Which one you find better is up to you. However, Valk is different than Go. Different, error handling, package management, coroutines, c-compatible, etc. If you don't like Go, you might like Valk.

Valk is also somewhat the only language without a mark/sweep GC. If you have experienced latency problems in other GC languages, you might want to try out Valk.

When not to use Valk:

- When you need very low-level control. E.g. custom assembly code / register access.

- When your program needs to run on niche infrastructure. We currently only support Linux x64/arm64, macOS x64/arm64 and Windows x64.

## Language design

- Our coroutines are stackful. They start small 4-32KB and grow automatically when using more stack space.

- Coroutines are single threaded. A coroutine will always run on the same thread it started on.

- Each thread manages its own memory, so a local collection never blocks other threads. Data can be shared with other threads, but that data will be tagged and is then handled by a slower cross-thread GC.

- The local GC has no timers or background threads. Collections happen at allocation thresholds, so a program behaves the same way every time you run it.

- We are a self hosted language with an embedded LLVM 22 backend. We depend on libc for system calls. Released compilers link with lld built into them, so no separate linker is needed; native macOS builds use Apple's linker.

- How to trust a self hosted compiler? You can compile the valk source with --ir to a single IR file. Then you can compile that IR file with clang to create your new valk compiler and at that point you know there is no hidden code inside the compiler.

## Contributions

The most helpful thing you can do is to create 3rd party packages.

If you want to work on the language itself, just hop on our discord and discuss with us what you want to change.

Either way, you should join our [discord](https://discord.gg/Dc75MPKUv9) 😊 Everyone is welcome. The more people, the better.

---

<div align="center"><p>
    <img height="200" src="misc/valk-logo.png" alt="Valk logo">
</p></div>
