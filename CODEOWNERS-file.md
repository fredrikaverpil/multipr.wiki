# `CODEOWNERS` file

## Change team

### Job yaml

```yml
search:
  github:
    method: code
    query: --owner myorg --filename .github/CODEOWNERS myteam
identify:
  - name: Find occurrence of team in CODEOWNERS file
    cmd: |
      rg --hidden 'myteam' -g CODEOWNERS
changes:
  - name: Update CODEOWNERS file
    cmd: sed -i 's/myteam/otherteam/g' .github/CODEOWNERS
```