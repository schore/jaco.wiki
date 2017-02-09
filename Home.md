Sample Ast Output

Input:
func xy1 () {
  ox = 1;
  var abc = 5;
  if (5 == abc) {
    ;
  }
}

func x3(ab) {
}

func z2(n,a,c) {}


func z3(n) {
  if (x == 0)
    if ( b)
    a = 1;
 else
    b = 2;
}

AstRoot
*    AstFunc
*    *    Term Token_KeywordFunc
*    *    Term Token_Identifier
*    *    Term Token_BraceLeft
*    *    Term Token_BraceRight
*    *    AstStmt
*    *    *    Term Token_SwiftLeft
*    *    *    AstStmtList
*    *    *    *    AstStmt
*    *    *    *    *    AstStmtAssignment
*    *    *    *    *    *    Term Token_Identifier
*    *    *    *    *    *    Term Token_OperatorAssign
*    *    *    *    *    *    AstExpr
*    *    *    *    *    *    *    AstAndExpr
*    *    *    *    *    *    *    *    AstEqExpr
*    *    *    *    *    *    *    *    *    AstAddExpr
*    *    *    *    *    *    *    *    *    *    AstMulExpr
*    *    *    *    *    *    *    *    *    *    *    AstPrimary
*    *    *    *    *    *    *    *    *    *    *    *    Term Token_Int
*    *    *    *    *    *    Term Token_Semilicon
*    *    *    *    AstStmt
*    *    *    *    *    AstStmtDeclaration
*    *    *    *    *    *    Term Token_KeywordVar
*    *    *    *    *    *    Term Token_Identifier
*    *    *    *    *    *    Term Token_OperatorAssign
*    *    *    *    *    *    AstExpr
*    *    *    *    *    *    *    AstAndExpr
*    *    *    *    *    *    *    *    AstEqExpr
*    *    *    *    *    *    *    *    *    AstAddExpr
*    *    *    *    *    *    *    *    *    *    AstMulExpr
*    *    *    *    *    *    *    *    *    *    *    AstPrimary
*    *    *    *    *    *    *    *    *    *    *    *    Term Token_Int
*    *    *    *    *    *    Term Token_Semilicon
*    *    *    *    AstStmt
*    *    *    *    *    AstStmtIf
*    *    *    *    *    *    Term Token_KeywordIf
*    *    *    *    *    *    AstParExpr
*    *    *    *    *    *    *    Term Token_BraceLeft
*    *    *    *    *    *    *    AstExpr
*    *    *    *    *    *    *    *    AstAndExpr
*    *    *    *    *    *    *    *    *    AstEqExpr
*    *    *    *    *    *    *    *    *    *    AstAddExpr
*    *    *    *    *    *    *    *    *    *    *    AstMulExpr
*    *    *    *    *    *    *    *    *    *    *    *    AstPrimary
*    *    *    *    *    *    *    *    *    *    *    *    *    Term Token_Int
*    *    *    *    *    *    *    *    *    *    Term Token_OperatorEq
*    *    *    *    *    *    *    *    *    *    AstAddExpr
*    *    *    *    *    *    *    *    *    *    *    AstMulExpr
*    *    *    *    *    *    *    *    *    *    *    *    AstPrimary
*    *    *    *    *    *    *    *    *    *    *    *    *    Term Token_Identifier
*    *    *    *    *    *    *    Term Token_BraceRight
*    *    *    *    *    *    AstStmt
*    *    *    *    *    *    *    Term Token_SwiftLeft
*    *    *    *    *    *    *    AstStmtList
*    *    *    *    *    *    *    *    AstStmt
*    *    *    *    *    *    *    *    *    Term Token_Semilicon
*    *    *    *    *    *    *    Term Token_SwiftRight
*    *    *    Term Token_SwiftRight
*    AstFunc
*    *    Term Token_KeywordFunc
*    *    Term Token_Identifier
*    *    Term Token_BraceLeft
*    *    AstIdList
*    *    *    Term Token_Identifier
*    *    Term Token_BraceRight
*    *    AstStmt
*    *    *    Term Token_SwiftLeft
*    *    *    Term Token_SwiftRight
*    AstFunc
*    *    Term Token_KeywordFunc
*    *    Term Token_Identifier
*    *    Term Token_BraceLeft
*    *    AstIdList
*    *    *    Term Token_Identifier
*    *    *    Term Token_Comma
*    *    *    Term Token_Identifier
*    *    *    Term Token_Comma
*    *    *    Term Token_Identifier
*    *    Term Token_BraceRight
*    *    AstStmt
*    *    *    Term Token_SwiftLeft
*    *    *    Term Token_SwiftRight
*    AstFunc
*    *    Term Token_KeywordFunc
*    *    Term Token_Identifier
*    *    Term Token_BraceLeft
*    *    AstIdList
*    *    *    Term Token_Identifier
*    *    Term Token_BraceRight
*    *    AstStmt
*    *    *    Term Token_SwiftLeft
*    *    *    AstStmtList
*    *    *    *    AstStmt
*    *    *    *    *    AstStmtIf
*    *    *    *    *    *    Term Token_KeywordIf
*    *    *    *    *    *    AstParExpr
*    *    *    *    *    *    *    Term Token_BraceLeft
*    *    *    *    *    *    *    AstExpr
*    *    *    *    *    *    *    *    AstAndExpr
*    *    *    *    *    *    *    *    *    AstEqExpr
*    *    *    *    *    *    *    *    *    *    AstAddExpr
*    *    *    *    *    *    *    *    *    *    *    AstMulExpr
*    *    *    *    *    *    *    *    *    *    *    *    AstPrimary
*    *    *    *    *    *    *    *    *    *    *    *    *    Term Token_Identifier
*    *    *    *    *    *    *    *    *    *    Term Token_OperatorEq
*    *    *    *    *    *    *    *    *    *    AstAddExpr
*    *    *    *    *    *    *    *    *    *    *    AstMulExpr
*    *    *    *    *    *    *    *    *    *    *    *    AstPrimary
*    *    *    *    *    *    *    *    *    *    *    *    *    Term Token_Int
*    *    *    *    *    *    *    Term Token_BraceRight
*    *    *    *    *    *    AstStmt
*    *    *    *    *    *    *    AstStmtIf
*    *    *    *    *    *    *    *    Term Token_KeywordIf
*    *    *    *    *    *    *    *    AstParExpr
*    *    *    *    *    *    *    *    *    Term Token_BraceLeft
*    *    *    *    *    *    *    *    *    AstExpr
*    *    *    *    *    *    *    *    *    *    AstAndExpr
*    *    *    *    *    *    *    *    *    *    *    AstEqExpr
*    *    *    *    *    *    *    *    *    *    *    *    AstAddExpr
*    *    *    *    *    *    *    *    *    *    *    *    *    AstMulExpr
*    *    *    *    *    *    *    *    *    *    *    *    *    *    AstPrimary
*    *    *    *    *    *    *    *    *    *    *    *    *    *    *    Term Token_Identifier
*    *    *    *    *    *    *    *    *    Term Token_BraceRight
*    *    *    *    *    *    *    *    AstStmt
*    *    *    *    *    *    *    *    *    AstStmtAssignment
*    *    *    *    *    *    *    *    *    *    Term Token_Identifier
*    *    *    *    *    *    *    *    *    *    Term Token_OperatorAssign
*    *    *    *    *    *    *    *    *    *    AstExpr
*    *    *    *    *    *    *    *    *    *    *    AstAndExpr
*    *    *    *    *    *    *    *    *    *    *    *    AstEqExpr
*    *    *    *    *    *    *    *    *    *    *    *    *    AstAddExpr
*    *    *    *    *    *    *    *    *    *    *    *    *    *    AstMulExpr
*    *    *    *    *    *    *    *    *    *    *    *    *    *    *    AstPrimary
*    *    *    *    *    *    *    *    *    *    *    *    *    *    *    *    Term Token_Int
*    *    *    *    *    *    *    *    *    *    Term Token_Semilicon
*    *    *    *    *    *    *    *    Term Token_KeywordElse
*    *    *    *    *    *    *    *    AstStmt
*    *    *    *    *    *    *    *    *    AstStmtAssignment
*    *    *    *    *    *    *    *    *    *    Term Token_Identifier
*    *    *    *    *    *    *    *    *    *    Term Token_OperatorAssign
*    *    *    *    *    *    *    *    *    *    AstExpr
*    *    *    *    *    *    *    *    *    *    *    AstAndExpr
*    *    *    *    *    *    *    *    *    *    *    *    AstEqExpr
*    *    *    *    *    *    *    *    *    *    *    *    *    AstAddExpr
*    *    *    *    *    *    *    *    *    *    *    *    *    *    AstMulExpr
*    *    *    *    *    *    *    *    *    *    *    *    *    *    *    AstPrimary
*    *    *    *    *    *    *    *    *    *    *    *    *    *    *    *    Term Token_Int
*    *    *    *    *    *    *    *    *    *    Term Token_Semilicon
*    *    *    Term Token_SwiftRight
*    Term Token_Eof

