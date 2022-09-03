  * [C++でCプリプロセッサを作ったり速くしたりしたお話](https://www.slideshare.net/kinukox/cc-55863339)
  * [blog dds: 2006-06-26 — Dave Prosser's C Preprocessing Algorithm](https://www.spinellis.gr/blog/20060626/)

```
expand(TS) /* recur, substitute, pushback, rescan */
{
    if TS is {} then
        return {};
    else if TS is THS • TS’ and T is in HS then
        return THS • expand(TS’);
    else if TS is THS • TS’ and T is a "()-less macro" then
        return expand(subst(ts(T), {}, {}, HS ∪ {T}, {}) • TS’);
    else if TS is THS • ( • TS’ and T is a "()’d macro" then
        check TS’ is actuals • )HS’ • TS’’ and actuals are "correct for T"
          return expand(subst(ts(T), fp(T), actuals, (HS∩HS’)∪{T}, {})•TS’’);

    note TS must be THS • TS’
    return THS • expand(TS’ );
}
```

```
subst(IS,FP,AP,HS,OS) /* substitute args, handle stringize and paste */
{
    if IS is {} then
        return hsadd(HS, OS);
    else if IS is # • T • IS’ and T is FP[i] then
        return subst(IS’, FP, AP, HS, OS • stringize(select(i, AP)));
    else if IS is ## • T • IS’ and T is FP[i] then
    {
        if select(i, AP) is {} then /* only if actuals can be empty */
            return subst(IS’, FP, AP, HS, OS);
        else
            return subst(IS’, FP, AP, HS, glue(OS, select(i, AP)));
    }
    else if IS is ## • THS’ • IS’ then
        return subst(IS’, FP, AP, HS, glue(OS, THS’));
    else if IS is T • ##HS’ • IS’ and T is FP[i] then
    {
        if select(i, AP) is {} then /* only if actuals can be empty */
        {
            if IS’ is T’ • IS’’ and T’ is FP[j] then
                return subst(IS’’, FP, AP, HS, OS • select(j, AP));
            else
                return subst(IS’, FP, AP, HS, OS);
        } else
            return subst(##HS’ • IS’, FP, AP, HS, OS • select(i, AP));
    }
    else if IS is T • IS’ and T is FP[i] then
        return subst(IS’, FP, AP, HS, OS • expand(select(i, AP)));

    note IS must be THS’ • IS’
    return subst(IS’, FP, AP, HS, OS • THS’);
}
```


.