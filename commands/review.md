# Command: /review

## Usage
```
/review                         Review current changes
/review --file src/auth.ts      Review a specific file
/review --security              Security-focused review
/review --performance           Performance-focused review
/review --accessibility         Accessibility-focused review
/review --full                  Full review (all dimensions)
```

## Description
Invokes the Reviewer agent on the specified scope. Returns a structured review report with BLOCK / REQUIRE / SUGGEST / PRAISE findings.

## Behavior
1. Load `agents/reviewer.md`
2. If `--security`: also load `agents/security-engineer.md`
3. If `--performance`: also load `agents/performance-engineer.md`
4. If `--accessibility`: also load `agents/ui-ux-designer.md`
5. Run the appropriate checklists
6. Return structured Reviewer Report

## Flags
```
--file <path>       Review a specific file
--security          Add security review layer
--performance       Add performance review layer
--accessibility     Add accessibility review layer
--full              Run all review types
--block-only        Return only BLOCK-level findings
```

## Output Format
```
## Reviewer Report

Status: APPROVED | REJECTED

### BLOCK (Must Fix)
...

### REQUIRE (Must Fix)
...

### SUGGEST (Optional)
...
```
