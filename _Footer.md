#################################

暴力枚举模板
def dfs(d,j):
            nonlocal path
            if j<0:
                c="".join(x for x in path)
                if c in s:
                    s.remove(c)
                    return
                else:
                    s.add(c)
                    return

            dfs(d,j-1)

            path.append(d[j])
            dfs(d,j-1)
            path.pop()

##################################