# Security & Verification

## Application Security

NeatShift takes security seriously:

1. **Open Source**: All code is publicly available for review
2. **Sigstore Signing**: Every release is cryptographically signed
3. **System Restore**: Automatic restore points before operations
4. **Error Prevention**: Built-in validation and safety checks

## Verifying Releases

All NeatShift releases are signed using Sigstore, a free and open-source signing service. Here's how to verify a release:

### Using Sigstore CLI

1. Install Sigstore:
```powershell
dotnet tool install --global Sigstore.Tool
```

2. Download the release files:
   - `NeatShift.exe`
   - `cert.pem`
   - `signature.sig`

3. Verify the signature:
```powershell
sigstore verify NeatShift.exe --certificate cert.pem --signature signature.sig
```

### Understanding Verification Results

- ✅ **Success**: The signature is valid and matches our GitHub repository
- ❌ **Failure**: Do not run the application if verification fails

## Administrator Privileges

NeatShift requires administrator privileges for:

1. **Creating Symbolic Links**: Windows security requirement
2. **System Restore Points**: System-level operation
3. **File Operations**: Moving protected files

## Privacy & Data Collection

NeatShift:
- Does not collect any user data
- Does not require internet connection
- Does not send any information to external servers

## Security Best Practices

When using NeatShift:
1. Always download from our official GitHub releases
2. Verify signatures before running
3. Keep system restore enabled
4. Review operations before confirming
5. Regularly check for updates

## Reporting Security Issues

Found a security issue?
1. Check our [Security Policy](https://github.com/BytexGrid/NeatShift/security/policy)
2. Report privately through GitHub Security Advisories
3. Do not disclose publicly until patched 