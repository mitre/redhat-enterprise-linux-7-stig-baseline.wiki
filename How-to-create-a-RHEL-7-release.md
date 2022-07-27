The RHEL-7 baseline allows the automation of building, testing, and deployment of the STIG pipeline. 
To create a release of the RHEL-7 so that it includes the latest STIG dependency, new updates or functionality, following the instruction posted here. 

These instructions ensures that the latest dependencies, or any changes are included, and the appropriate tags when making a release are specified.

Follow the steps listed below:
<details>
  <summary>1. Ensure you have the most recent commits to the RHEL-7 baseline locally.</summary>

  - If this is the first time accessing the repository run:
    - `git clone <repo>`
  - If the repository was previously cloned locally run:
    - `git pull`  
</details>

<details>
  <summary>2. Determine the new RHEL-7 version.</summary>

To determine the new RHEL-7 version number, first identify the latest version of the RHEL-7, found under the `Releases` section of the main [GitHub page](https://github.com/mitre/redhat-enterprise-linux-7-stig-baseline), then determine what segment of the version need to be incremented depending on the type of change. The RHEL-7 and STIG versioning follow the guidelines provided [Semantic Versioning 2.0.0](https://semver.org/)

The table below indicates how and what segment of the RHEL-7s version number should be incremented based on applied changes to the STIG:
| UPDATE  | RHEL-7 VERSION NUMBER |
| --- | --- |
| STIG new patch version | Increment RHEL-7 patch version |
| STIG new minor version | Match RHEL-7 minor version to STIG |
| STIG new major version | Match RHEL-7 major version to STIG |

</details>

<details>
  <summary>3. Update inspec.yml and README.md files.</summary>
Ensure that the updated release of RHEL-7 is updated in the inspec.yml and README.md files. Remember to update the files on Github using the following commands:

   - add changes: `git add .`

   - commit changes: `git commit -s -m "Updated inspec.yml and README.md files to use new STIG version and updated RHEL-7 version number"`

</details>

<details>
  <summary>4. Updated RHEL-7 version based of the following criteria.</summary>

  **a. For updating the same STIG version change:**
  - Create a release tag with annotations by doing the following. The annotation will be displayed in the release notes.
    - (You can view RHEL-7 tags by writing `git tag`)
    - Add the new release tag (ex tag name full: `v1.0.6`) with an annotation. This tag name full is the new version of the RHEL-7, and is only required to have the same major and minor version numbers as the STIG, but can have different patch numbers.
      - Ex: `git tag -a -m "Using STIG version v1.0.6" <tagNameFull>`
    - Delete previous major release tag (ex tag name major: `v1`) by running
      - Ex: `git push origin :refs/tags/<tagNameSTIG>`
    - Re-add the major release tag (ex tag name major: `v1`) to reference the latest RHEL-7 semantic version tag. You can use the same annotation. Notice this includes a force flag: `-f`.
       - Ex: `git tag -f -a -m "Using STIG version v1.0.6" <tagNameSTIG>`
    - Push the tags to the remote repository. `git push --atomic origin main <tagNameFull> <tagNameSTIG>`
    - If you receive an error when pushing the tag, try pushing individually with: 
       - `git push origin tag <tagNameFull>`
       - `git push origin tag <tagNameSTIG>`

  **b. For updating STIG to a new version:**
- Create a release tag with annotations by doing the following. The annotation will be displayed in the release notes.
- (You can view RHEL-7 tags by writing `git tag`)
- Add the new release tag from step 2 (ex tag name full: `v1.2.1`) with an annotation. This tag name full is the new version of the RHEL-7, and is only required to have the same major and minor version numbers as the STIG, but can have different patch numbers.
- Ex: `git tag -a -m "Using STIG version v1.0.6" <tagNameFull>`
- Add the major release tag (ex tagNameSTIG: `v1`) to reference the latest RHEL-7 semantic version tag. You can use the same annotation.
- Ex: `git tag -f -a -m "Using STIG version v1.0.6" <tagNameSTIG>`
- Push the tags to the remote repository. `git push --atomic origin <branch name> <tagNameFull> <tagNameSTIG>`

</details>

<details>
   <summary>5. Release the newly tagged version.</summary>

   - Click "Releases" on the main [GitHub page](https://github.com/mitre/redhat-enterprise-linux-7-stig-baseline)
   - Check to make sure that the release version at the top matches the one you've added
   - Take note of the hash value on the left side of the page
   - Click the "Tags" tab at the top
   - Check to make sure that the tag at the top matches the release version
   - Compare the hash value from the "Releases" tab and make sure that it matches the corresponding tag hash value
   - Wait for the `draft-release` workflow to complete.
   - Click "Releases"
   - Click on the newly drafted release and click the edit button to edit the draft
   - If not already checked, check "Publish this release to the GitHub Marketplace"
   - Click "Publish release"
</details>

<details>
   <summary>Optional Information: Running Dependabot manually to detect latest dependency updates and update node modules</summary>

1. Ensure the RHEL-7 has the latest version of the mitre/saf node module by manually running a dependabot check if necessary.
   - From the saf_action GitHub page, click "Insights" from the top menu bar.
   - Click "Dependency Graph" on the left menu list
   - Click "Dependabot"
   - Click "Last checked X days/hours ago"
   - Click "Check for updates"
2. Wait for the Dependabot check and the "Auto Approve and Merge Dependabot PRs" workflow to complete, building the latest node modules. (This can be seen by clicking the "Actions" option in the top menu.)
</details>