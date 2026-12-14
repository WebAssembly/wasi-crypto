
# Module: wasi_ephemeral_crypto_signatures_batch

## Table of contents

### Types list:

[**[All](#types)**] - [_[`crypto_errno`](#crypto_errno)_] - [_[`signature`](#signature)_] - [_[`signature_state`](#signature_state)_] - [_[`signature_verification_state`](#signature_verification_state)_] - [_[`signature_sign_result`](#signature_sign_result)_] - [_[`signature_results`](#signature_results)_] - [_[`signature_verification_input`](#signature_verification_input)_] - [_[`signature_verification_results`](#signature_verification_results)_]

### Functions list:

[**[All](#functions)**] - [[`batch_signature_state_sign()`](#batch_signature_state_sign)] - [[`batch_signature_state_verify()`](#batch_signature_state_verify)]

## Types

### _[`crypto_errno`](#crypto_errno)_

Enumeration with tag type: `u16`, and the following members:

* **`success`**: _[`crypto_errno`](#crypto_errno)_
* **`guest_error`**: _[`crypto_errno`](#crypto_errno)_
* **`not_implemented`**: _[`crypto_errno`](#crypto_errno)_
* **`unsupported_feature`**: _[`crypto_errno`](#crypto_errno)_
* **`prohibited_operation`**: _[`crypto_errno`](#crypto_errno)_
* **`unsupported_encoding`**: _[`crypto_errno`](#crypto_errno)_
* **`unsupported_algorithm`**: _[`crypto_errno`](#crypto_errno)_
* **`unsupported_option`**: _[`crypto_errno`](#crypto_errno)_
* **`invalid_key`**: _[`crypto_errno`](#crypto_errno)_
* **`invalid_length`**: _[`crypto_errno`](#crypto_errno)_
* **`verification_failed`**: _[`crypto_errno`](#crypto_errno)_
* **`rng_error`**: _[`crypto_errno`](#crypto_errno)_
* **`algorithm_failure`**: _[`crypto_errno`](#crypto_errno)_
* **`invalid_signature`**: _[`crypto_errno`](#crypto_errno)_
* **`closed`**: _[`crypto_errno`](#crypto_errno)_
* **`invalid_handle`**: _[`crypto_errno`](#crypto_errno)_
* **`overflow`**: _[`crypto_errno`](#crypto_errno)_
* **`internal_error`**: _[`crypto_errno`](#crypto_errno)_
* **`too_many_handles`**: _[`crypto_errno`](#crypto_errno)_
* **`key_not_supported`**: _[`crypto_errno`](#crypto_errno)_
* **`key_required`**: _[`crypto_errno`](#crypto_errno)_
* **`invalid_tag`**: _[`crypto_errno`](#crypto_errno)_
* **`invalid_operation`**: _[`crypto_errno`](#crypto_errno)_
* **`nonce_required`**: _[`crypto_errno`](#crypto_errno)_
* **`invalid_nonce`**: _[`crypto_errno`](#crypto_errno)_
* **`option_not_set`**: _[`crypto_errno`](#crypto_errno)_
* **`not_found`**: _[`crypto_errno`](#crypto_errno)_
* **`parameters_missing`**: _[`crypto_errno`](#crypto_errno)_
* **`in_progress`**: _[`crypto_errno`](#crypto_errno)_
* **`incompatible_keys`**: _[`crypto_errno`](#crypto_errno)_
* **`expired`**: _[`crypto_errno`](#crypto_errno)_

> Error codes.


---

### _[`signature`](#signature)_
Alias for `handle`.


> A signature.


---

### _[`signature_state`](#signature_state)_
Alias for `handle`.


> A state to absorb data to be signed.
> 
> After a signature has been computed or verified, the state remains valid for further operations.
> 
> A subsequent signature would sign all the data accumulated since the creation of the state object.


---

### _[`signature_verification_state`](#signature_verification_state)_
Alias for `handle`.


> A state to absorb signed data to be verified.


---

### _[`signature_sign_result`](#signature_sign_result)_
Tuple, representing (_[`signature`](#signature)_, _[`crypto_errno`](#crypto_errno)_).


> The result of a signature sign operation. A pair of the signature and an error code.


---

### _[`signature_results`](#signature_results)_
Alias for _[`signature_sign_result`](#signature_sign_result)_ mutable slice.


> A list of signature_sign results.


---

### _[`signature_verification_input`](#signature_verification_input)_
Tuple, representing (_[`signature_verification_state`](#signature_verification_state)_, _[`signature`](#signature)_).


> A tuple of a signature verification state and the signature to verify.
> 
> Used for grouping signature verification state to be verified with the signature to verify.
> Used with batch_signature_state_verify().


---

### _[`signature_verification_results`](#signature_verification_results)_
Alias for _[`crypto_errno`](#crypto_errno)_ mutable slice.


---

## Functions

### [`batch_signature_state_sign()`](#batch_signature_state_sign)
Returned error type: _[`crypto_errno`](#crypto_errno)_

#### Input:

* **`states`**: _[`signature_state`](#signature_state)_ mutable slice

#### Output:

* _[`signature_results`](#signature_results)_ mutable pointer

> Compute a batch of signatures.
> 
> This is a batch version of the signature_state_sign operation and is an extension of the wasi_ephemeral_crypto_signatures module.
> 
> The batch operation returns an error code of type $crypto_errno that
> indicates if the batch was processed or if the batch could not be
> processed.
> 
> Batch processing error codes:
> - `success`: Batch was processed. The status of each operation is indicated in the results list.
> - `not_implemented`: Batch functionality is not supported.
> - `unsupported_feature`: Inconsistent operations within the batch, e.g. not all operations in the batch use the same algorithm.
> 
> If the batch was processed, there is one result for every state, in the
> same order. Each of them is a pair of a signature and a $crypto_errno
> error code. The error code indicates if that operation succeeded or
> failed. The signature is only valid if the error code indicates success.
> 
> Every valid signature is a new handle, to be closed with signature_close()
> once it is not needed any more.
> 
> Example usage:
> 
> ```rust
> let kp_handle = keypair_import(AlgorithmType::Signatures, "Ed25519", encoded, KeypairEncoding::Raw)?;
> 
> let mut state_handles = Vec::new();
> 
> let state_handle = signature_state_open(kp_handle)?;
> signature_state_update(state_handle, b"message part 1")?;
> signature_state_update(state_handle, b"message part 2")?;
> state_handles.push(state_handle);
> 
> let state_handle = signature_state_open(kp_handle)?;
> signature_state_update(state_handle, b"message part 1")?;
> signature_state_update(state_handle, b"message part 2")?;
> state_handles.push(state_handle);
> 
> let results = batch_signature_state_sign(state_handles)?;
> 
> for (sig_handle, errno) in results {
> if errno == CryptoErrno::Success {
> let raw_sig = signature_export(sig_handle, SignatureEncoding::Raw)?;
> signature_close(sig_handle)?;
> }
> }
> ```


---

### [`batch_signature_state_verify()`](#batch_signature_state_verify)
Returned error type: _[`crypto_errno`](#crypto_errno)_

#### Input:

* **`states`**: _[`signature_verification_input`](#signature_verification_input)_ mutable slice

#### Output:

* _[`signature_verification_results`](#signature_verification_results)_ mutable pointer

> Verify a batch of signatures.
> 
> This is a batch version of the signature_verification_state_verify operation and is
> an extension of the wasi_ephemeral_crypto_signatures module.
> 
> The batch operation returns an error code of type $crypto_errno that
> indicates if the batch was processed (`success`) or if the batch could
> not be processed.
> 
> Batch processing failure cases are:
> - `not_implemented`: Batch functionality is not supported.
> - `unsupported_feature`: Inconsistent operations within the batch, e.g. not all operations in the batch use the same algorithm.
> 
> If the batch was processed, a list of verification results is produced.
> Each entry in the input list has a corresponding error state returned
> in the verification results list to indicate if the verification
> succeeded or encountered an error.
> 
> Example usage:
> 
> ```rust
> let pk_handle = publickey_import(AlgorithmType::Signatures, "Ed25519", encoded, PublicKeyEncoding::Raw)?;
> 
> let mut batch = Vec::new();
> 
> let state_handle = signature_verification_state_open(pk_handle)?;
> signature_verification_state_update(state_handle, b"message part 1")?;
> signature_verification_state_update(state_handle, b"message part 2")?;
> batch.push((state_handle, signature1));
> 
> let state_handle = signature_verification_state_open(pk_handle)?;
> signature_verification_state_update(state_handle, b"message part 1")?;
> signature_verification_state_update(state_handle, b"message part 2")?;
> batch.push((state_handle, signature2));
> 
> let results = batch_signature_state_verify(batch)?;
> ```


---

