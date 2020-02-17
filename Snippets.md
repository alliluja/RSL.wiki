# Реализованные сниппеты
## head
    // ===========================================================================
    //            Copyright (c) 1993 - ${CURRENT_YEAR} R-Style Softlab
    //                      All Rights Reserved.
    //
    //  System      : ${1:RS-Bank}
    //  File name   : ${TM_FILENAME}
    //  Date        : ${CURRENT_DATE}.${CURRENT_MONTH}.${CURRENT_YEAR}
    //  Description : ${2:Description}
    //  Programmer  : ${3:Programmer}
    //  Remarks     : $0
    //
    // ===========================================================================

## macro
    ${1:private} macro ${2:name} (${3:extVar})${4:return}
       var result = null;
       $0
    return result;
    end;

## while
    while (${1:expr})
       $0
    end;

## db
    debugbreak;

## fora
    for (var ${1:item}, ${2:itemlist})
       $0
    end;

## for
    for (var i, ${1:begin}, ${2:end}, ${3:loop})
       $0
    end;

## if
    if (${1:cond})
       $0
    end;

## ife
    if (${1:cond})
    elif (${2:elseCond})
       $0
    end;

## ifelse
    if (${1:cond})
       ${2://true}
    else
       ${3://false}
    end;

## todo
    TODO: $0

## fixme
    FIXME: $0