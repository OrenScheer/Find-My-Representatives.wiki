* Unit testing for Utils.isValidPostalCode() is found [here](https://github.com/OrenScheer/Find-My-Representatives/blob/master/app/src/test/java/com/example/findmyrepresentatives/UtilsTest.kt).

* Otherwise, testing is done manually. The following all behaved as expected:
  * Finding representatives using current device location.
  * Postal codes that don't exist result in an error message displayed (EOE 0E0).
  * Postal codes where the API returns a response but no representatives result in an error message (N0N 0N0).
  * Postal codes where the API returns representatives_centroid but not representatives_concordance results in a complete list (T5J 1B8).
  * Postal codes where the API returns representatives_concordance but not representatives_centroid results in a complete list.
  * Postal codes where the API returns both representatives_concordance and representatives_centroid results in a complete list (H4C 2H6).
  * Trying to use the app while in Airplane mode results in an error message.