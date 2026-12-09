---
name: inline-pr-review
description: Fetch a Pull Request by URL, review the diff, and post line-by-line inline review comments directly onto the PR files using the GitHub/GitLab API.
argument-hint: <pr-or-mr-url>
---

# Inline Pull Request Review Commenter

Review a PR/MR from its URL and attach inline comments directly to the relevant file paths and line numbers in the diff.

## Step-by-Step Procedure

1. **Parse the URL.**
   - Extract `host`, `owner`, `repo`, and `pr_number` from the URL (e.g., `https://github.com`).

2. **Fetch Diff & Head Commit SHA.**
   - **GitHub:**
      - Get head commit SHA:
        `gh pr view <url> --json headRefOid -q .headRefOid`
      - Get the unified diff with line numbers:
        `gh pr diff <url>`
   - **GitLab:**
      - Get diff metadata (base_sha, head_sha, start_sha):
        `glab api projects/<url-encoded-path>/merge_requests/<mr_number>/versions`
      - Get diff:
        `glab mr diff <mr_number> -R <group/project>`

3. **Identify Line-Level Issues.**
   - Inspect every added (`+`) line in the diff.
   - Calculate the **exact new-file line number** from the `@@ -old,count +new,count @@` hunk headers. (Only comment on lines that appear in the diff; commenting outside the diff hunk causes a 422 API error).
   - For each issue found, record:
      - `path`: relative file path (e.g., `src`)
      - `line`: integer line number on the `RIGHT` side of the diff
      - `body`: clear explanation + suggested fix

4. **Build JSON Payload & Submit Review.**
   - **For GitHub:** Write `/tmp/review-payload.json` with this exact schema:
     ```json
     {
       "commit_id": "<HEAD_REF_OID>",
       "body": "Overall review summary goes here.",
       "event": "COMMENT",
       "comments": [
         {
           "path": "path/to/file.ext",
           "line": 42,
           "side": "RIGHT",
           "body": "**Issue:** Explanation and concrete fix."
         }
       ]
     }
     ```
   - Submit the review via `gh api`:
     ```bash
     gh api repos/<owner>/<repo>/pulls/<pr_number>/reviews \
       --method POST \
       --input /tmp/review-payload.json
     ```
   - **For GitLab:** For each inline comment, call the discussions endpoint:
     ```bash
     glab api projects/<url-encoded-path>/merge_requests/<mr_number>/discussions \
       --method POST \
       -f body="**Issue:** Explanation" \
       -f "position[position_type]=text" \
       -f "position[base_sha]=<BASE_SHA>" \
       -f "position[start_sha]=<START_SHA>" \
       -f "position[head_sha]=<HEAD_SHA>" \
       -f "position[new_path]=path/to/file.ext" \
       -f "position[new_line]=42"
     ```

5. **Cleanup & Verify.**
   - Delete `/tmp/review-payload.json`.
   - Print the `html_url` returned by the API response so the user can verify the inline comments on the PR.
