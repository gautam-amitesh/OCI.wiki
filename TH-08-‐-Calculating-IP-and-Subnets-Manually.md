# IPv4 Address Calculation

**Internet Protocol version 4 (IPv4)** is a unique 32-bit number, divided into four segments using a _period_ (.) for better readability. This means each segment consists of 8 bits, and in networking, a group of 8 bits is called an **octet**. In _machine language_, a bit is a physical state of a transistor that can only be **off (0)** or **on (1)**.

## Possible Combinations

Since an IPv4 address consists of 32 bits, and each bit can have two possible values (0 or 1), the total number of possible combinations in an **_octet_** is 2<sup>8</sup> (256), and in a 32-bit number it is 2<sup>32</sup> (4,294,967,296).

<img width="773" height="312" alt="32bitNumberRepresentation drawio" src="https://github.com/user-attachments/assets/e9f6919e-a92a-42b8-844c-3b8955c5c45e" />

## Convert Binary format IPv4 Address into Decimal

If a bit contains a value of **1 (on)**, then the decimal equivalent is 2<sup>n</sup>, where n is the **_index (0 to n)_** of the bit calculated from the right side. If the value is **0 (off)**, then the decimal equivalent is 0. To calculate the decimal value of a binary number with multiple bits, add all the decimal equivalents for every bit.

<img width="801" height="541" alt="binaryIPv4AddressToDecimal drawio" src="https://github.com/user-attachments/assets/ca3582ac-b66a-4826-8d98-6965858137e2" />

The above diagram also shows how an 8-bit number starts from 0 and goes up to 255, and why this limit is not from 1 to 256.

# Subnets Calculation

Using **Subnet Masking**, we freeze a particular part of a 32-bit IP address, and then we get unique IPs using the leftover unfrozen part. For example, if we have an IP address `10.0.0.0` and we freeze the first 24 bits, we are left with 8 bits. By manipulating these 8 bits, we can obtain 256 unique combinations of IP addresses.

<img width="902" height="612" alt="subnetsCalculation drawio" src="https://github.com/user-attachments/assets/3c914194-d7f6-4ece-89c4-c1cc3bd269e7" />
