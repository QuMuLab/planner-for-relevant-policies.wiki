# Changelog #

Latest merge from FD trunk: [May 1st, 2014](https://bitbucket.org/haz/planner-for-relevant-policies/commits/dbc1bfd74014a137174d66b8aeb054b3158240d5?at=default)

### **v0.3** (current) ###
* Added the [PO-PRP](https://github.com/QuMuLab/planner-for-relevant-policies/wiki/PO-PRP) variant for solving contingent planning problems
* Added a script to convert FOND domains to fault-tolerant domains
* Improved the information output by the planner
* Fixed a bug that prevented long argument lists (>= 10) from being parsed
* Fixed [a bug](https://bitbucket.org/haz/planner-for-relevant-policies/commits/fa3ee86cd170f5665663188435cf8c2697493473) that rarely appeared (i.e., not in any of the existing FOND domains)
* Changed how ```forall``` conditions are parsed so that an ```and``` clause is created in lieu of axioms
* Added the option to run one final round of policy improvement with deadend detection disabled (useful when deadend detection prevents the closure of leaf nodes that have a weak plan and no strong cyclic plan)
* Put in a method for testing changes to PRP through a simple A-B testing scheme (see [here](Scripts))
* Fixed [a bug](https://bitbucket.org/haz/planner-for-relevant-policies/commits/45057a42f950c5664461ae15f7017b763fbf3de5) with fault-tolerant script for actions with atomic preconditions
* Fixed [a bug](https://bitbucket.org/haz/planner-for-relevant-policies/commits/53a51e57d190ebffc8a4189dbb3ff7e985cc3e45) with deadends being detected in the update policy phase but not in the JIC loop proper
* Fixed [a bug](https://bitbucket.org/haz/planner-for-relevant-policies/commits/b5498738172f1af39e0f9e1e68f68c52293521c7) that caused a rare case of self-looping in the policy given the new "best effort" method of policy usage
* Added the feature for compressing the solution prior to output (see [--optimize-final-policy](https://bitbucket.org/haz/planner-for-relevant-policies/wiki/Usage))
* Added a [lightweight parsing library](https://bitbucket.org/haz/planner-for-relevant-policies/commits/bb5e28b717d66c386c90937af85110701867a5de) to load PRP solutions for external use

### **v0.2**: Cond-PRP & Bug Fix ###
* Corresponds to [this version](https://bitbucket.org/haz/planner-for-relevant-policies/commits/70144947f898e08b7b1aa5e4eb99c96ad8162998?at=default)
* Added support for conditional effects
* Added a validator script for PRP and Grendel
* Added more export options for the final policy
* Drastically improved the code and technique for strong cyclic detection
* Fixed a bug that caused some deadends to cause crashes
* Fixed a bug that reported some plans to be erroneously reported as strong cyclic

### **v0.1**: Original Release ###
* Corresponds roughly to [this version](https://bitbucket.org/haz/planner-for-relevant-policies/commits/6a88da69805860ef488dfbe3dc7fbe9e0db4b0f4)
* All the standard PRP stuff from the [2012 paper](http://haz.ca/papers/muise-icaps2012-fond.pdf)
* Not recommended for usage, as a number of bugs have been fixed