![CASI GItFlow-complex gitflow](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-1/assets/115115944/aceee593-3d73-43c5-b0a9-c224c9b7ef20)

#### Git Branches Explained:
1. **master:**
	- Production-ready version of the project. Contents should have been thoroughly tested and are ready for deployment.

2. **developer:**
	- Integration branch where developers merge their feature branches.

3. **feature branches:**
	- Created for developing new features or implementing specific tasks. Branched off the **developer** branch.
	-  Naming convention: **feature-I#** (e.g., **feature-I21**)

4. **bugfix branches:**
	- Created to address and fix bugs found in the codebase. Branched off the **develop** or feature branches that require bug fixing.
	- Naming convention: **bugfix-I#** (e.g., **bugfix-I16**)
	
5. **Config branches**
	- Addressing configuration related issues.
	- Naming convention: **config-I#** (e.g., **config-I10**)

7. **spike branches:**
	- Created for testing new ideas or experimental features. These branches are not explicitly shown in the diagram but exist as a parallel path for experimentation.
	- Naming convention: **spike** (e.g., **SPIKE-some-idea**)

#### Commit Messages in Git:
- **feat:** Use this prefix for commits related to new features.

	 |``` git commit -m "feat: Add new feature XYZ" ```|

- **fix:** Use this prefix for commits that address bug fixes.

	| ```git commit -m "fix: Resolve issue ABC"``` |

- **refactor:** Apply this prefix for commits related to code refactoring.

	| ```git commit -m "refactor: Improve function XYZ"``` |

- **chore:** Use this prefix for general tasks, maintenance, or non-functional changes.

	|```git commit -m "chore: Update dependencies"```|

- **breaking change:** The new version of the software isn't fully compatible with the previous one. It might need changes to existing code or configurations to work correctly (Prefixed with "!").

        |```git commit -m "chore: Update dependencies"```|

#### Git Workflow

1. **Create Feature Branch:**
    - Create a feature branch off the `developer` branch.
    
2. **Merge Feature into Developer:**
    - Once the feature is complete, merge it back into the `developer` branch.
    - If necessary, create a bugfix branch off `developer` to address issues found during feature development.
    
3. **Create Bugfix Branch:**
    - Create a bugfix branch off the `developer` branch to fix issues found.

4. **Merge Bugfix into Developer:**
    - Once bug fixes are complete, merge the bugfix branch back into the `developer` branch.
    
5. **Merge Developer into Master:**
    - Merge the `developer` branch into `master`. GitHub Actions should run tests before completing the merge.

6. **Deploy:**
    - If the `master` branch has been tested and cleared, deployment can start.