## RESOLUTION MANAGER EVENTS

- [ ] handleResolutionTypeCreated
  - [ ] resolutionType, via `resolutionManager.resolutionTypes(event.params.typeIndex)`

- [x] handleResolutionRejected (no blockchain deps)

- [ ] handleResolutionVoted
  - [ ] resolutionResult, via `resolutionManager.getResolutionResult(resolutionId)`
  - [ ] maybeDelegated, via `voting.try_getDelegateAt(voterAddress, snapshotId)`
  - [ ] delegatedAddress
  - [ ] resolutionVoterVotingPower
  - [ ] resolutionVoterDelegatedVotingPower

- [ ] handleResolutionExecuted
  - [ ] executionTimestamp

- [ ] handleResolutionUpdated
  - [ ] executionDetails of resolutionId
  - [ ] resolution dataURI (ipfs)
  - [ ] resolution typeId
  - [ ] resolution yesVotesTotal
  - [ ] resolution isNegative
  - [ ] resolution addressedContributor
  - [ ] resolution snapshotId

- [ ] handleResolutionCreated
  - [ ] executionDetails of resolutionId
  - [ ] resolution dataURI (ipfs)
  - [ ] resolution typeId
  - [ ] resolution yesVotesTotal
  - [ ] resolution isNegative
  - [ ] resolution addressedContributor
  - [ ] resolution snapshotId

- [ ] handleResolutionApproved
  - [ ] resolution approveTimestamp
  - [ ] ~resolution snapshotId~ see below
  - [ ] totalVotingPower, via `voting.getTotalVotingPowerAt(resolutionEntity.snapshotId)`
  - [ ] all resolution possible voters' voting power
  - [ ] maybeDelegated (via `voting.try_getDelegateAt(Address.fromString(voterAddress.toHex()),resolutionEntity.snapshotId)`

