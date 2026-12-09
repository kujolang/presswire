# Record listing performance

PressWire now skips SHA-256 when listing records. Listing consumes the parsed record and still applies the same rooted reads, size limits, identity checks, ordering and pagination. Direct record loading continues to return the checksum used for audit verification.

Five alternating samples listed 35 synthetic records totaling about 7.6 MB with Kujo 1.10.0 on Intel macOS. Against baseline b3f0f275d5004ae9e62bae55078b98001848a686, the median fell from 106.29 ms to 46.79 ms, a 56.0% reduction. All ten complete page results had identical SHA-256 hashes. This fixture measures listing and includes filesystem reads and JSON parsing.

The complete validation script passed on Kujo 1.5.0, 1.6.0 and 1.10.0, including storage, audit and concurrent-publication tests.
