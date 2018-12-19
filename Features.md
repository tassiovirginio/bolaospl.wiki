This section describes the features of the SISBOLAO Project, its type (Mandatory / Optional / Alternative) and its functionalities:

### **Feature**: Base

**Type**: Mandatory

**Description**: The BASE feature is responsible for managing the basic functions of the system. It has a set of child features: Login (Mandatory), UserRegistration (Mandatory), RecoverPassword (Mandatory) and Database (Mandatory). The Database has a set of child features too: H2 (Alternative), MySql (Alternative), HSBD (Alternative).

**Related Classes**: WicketApllication.java; application.properties; UsuarioBusiness.java; UsuarioDAO.java; Usuario.java; LoginPage.java; SignUpPage.java; RecuperarPage.java; DetalhesUsuarioPage.java.

**Related Pages**:  LoginPage.html; SignUpPage.html; RecuperarPage.html; DetalhesUsuarioPage.html.




### **Feature**: Championship

**Type**: Mandatory

**Description**: The CHAMPIONSHIP feature is responsible for managing the existing championships in the system. It has a set of child features: Cup (OR) and RunningPoints (OR). The Cup has children features too: GroupStage (Alternative) and PlayOff (Alternative).

**Related Classes**: CampeonatoBusiness.java; CampeonatoDAO.java; Campeonato.java; CampeonatoPage.java;  CreateCampeonatoPage.java; JogoBusiness.java; JogoDAO.java; Jogo.java; JogosPage.java; CreateJogosPage.java.

**Related Pages**: CampeonatoPage.html; CreateCampeonatoPage.html; JogosPage.html; CreateJogosPage.html.




### **Feature**: Sweepstakes

**Type**: Mandatory

**Description**: The Sweepstakes feature is responsible for sweepstake management activities. It has a set of child features: Betting (Mandatory), Results (Mandatory), SpecificRanking (Optional), Members (Mandatory), Awards (Optional). The Betting feature has a set of child features: Winner (Mandatory) and Scoreboard (Mandatory). The Winner feature has children features: WinnerScore (Alternative) and TimeWinner (Alternative). The Awards feature has children features: Online (Alternative) and Offline (Alternative).

**Related Classes**: BolaoBusiness.java; GrupoBusiness.java; ApostaBusiness.java; BolaoDAO.java; ApostaDAO.java;     GrupoDAO.java; Aposta.java; Bolao.java; Grupo.java; ApostaPage.java; CreateBolaoPage.java; CreateGrupoPage.java;     ListApostaPage.java; ListBolaoPage.java; RankingBolaoPage.java.

**Related Pages**: ApostaPage.html; CreateBolaoPage.html; CreateGrupoPage.html; ListApostaPage.html;    ListBolaoPage.html; RankingBolaoPage.html.




### **Feature**: Ranking

**Type**: Mandatory

**Description**: The Ranking feature is responsible for managing the General Ranking of Participants of all Sweepstakes.

**Related Classes**: RankingPage.java.

**Related Pages**: RankingPage.html.



### **Feature**: Financial

**Type**: Optional.

**Description**: The Financial feature is responsible for the financial management of the system. It has a child feature called Contribution (Optional).




