# Introduction

LunaticSea introdute plugin system wo make to more customizable without modify the source code. But due to security issue, LunaticSea will also have plugin  attestation system to make sure your module is safe enough to run in your bot. You can config your security level in `config.toml`. Below is all the meanings of each attestation.

# MEET_STRONG_ATTESTATION
The strongest attestation level, requirements:
- Require [MEET_PLUGIN_ATTESTATION](#MEET_PLUGIN_ATTESTATION)
- Require [MEET_BASIC_ATTESTATION](#MEET_BASIC_ATTESTATION)
- Require file hash match with `LunaticSea Verified Plugin Repository (LsVPR)`
- Require current binary match with the latest one (Will look later)
- Require current fingerprint match with `LunaticSea Verified Plugin Fingerprint List (LsVPFL)`

# MEET_PLUGIN_ATTESTATION
The medium attestation level, requirements:
- Require [MEET_BASIC_ATTESTATION](#MEET_BASIC_ATTESTATION)
- `require` function only use specific library
- Extended API class hash must be match with provided api class
- Fingerprint bot version must match with current bot version
- Target version not older or newer that the setted in bot config

# MEET_BASIC_ATTESTATION
The lowest attestation level, requirements:
- Require fingerprint with this format `module_name/LunaticSea/target_bot_version/minimum_bot_version/random_string_length_10`
- Require return as a class

# NO_ATTESTATION
If you see this, your current installed module does not meet any attestation level and may dangerous. Bot will automatically block this type of module