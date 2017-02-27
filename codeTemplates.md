<?xml version="1.0" encoding="UTF-8" standalone="no"?><templates><template autoinsert="false" context="gettercomment_context" deleted="false" description="Comment for getter method" enabled="true" id="org.eclipse.jdt.ui.text.codetemplates.gettercomment" name="gettercomment">/** &#13;
* @return ${bare_field_name} &#13;
*/</template><template autoinsert="false" context="settercomment_context" deleted="false" description="Comment for setter method" enabled="true" id="org.eclipse.jdt.ui.text.codetemplates.settercomment" name="settercomment">/**
 * @param ${param} the ${bare_field_name} to set
 */</template><template autoinsert="false" context="constructorcomment_context" deleted="false" description="Comment for created constructors" enabled="true" id="org.eclipse.jdt.ui.text.codetemplates.constructorcomment" name="constructorcomment">/** &#13;
* &lt;p&gt;Title: &lt;/p&gt; &#13;
* &lt;p&gt;Description: &lt;/p&gt; &#13;
* ${tags} &#13;
*/</template><template autoinsert="false" context="filecomment_context" deleted="false" description="Comment for created Java files" enabled="true" id="org.eclipse.jdt.ui.text.codetemplates.filecomment" name="filecomment">/**   &#13;
 *  Licensed to the Apache Software Foundation (ASF) under one&#13;
 * or more contributor license agreements.  See the NOTICE file&#13;
 * distributed with this work for additional information&#13;
 * regarding copyright ownership.  The ASF licenses this file&#13;
 * to you under the Apache License, Version 2.0 (the&#13;
 * "License"); you may not use this file except in compliance&#13;
 * with the License.  You may obtain a copy of the License at&#13;
 *&#13;
 *   http://www.apache.org/licenses/LICENSE-2.0&#13;
 *&#13;
 * Unless required by applicable law or agreed to in writing,&#13;
 * software distributed under the License is distributed on an&#13;
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY&#13;
 * KIND, either express or implied.  See the License for the&#13;
 * specific language governing permissions and limitations&#13;
 * under the License.&#13;
 *&#13;
* @Title: ${file_name} &#13;
* @Package ${package_name} &#13;
* @Description: ${todo}(用一句话描述该文件做什么) &#13;
* @author ${user}  &#13;
* @date ${date} ${time} &#13;
* @version V1.0   &#13;
*/</template><template autoinsert="false" context="typecomment_context" deleted="false" description="Comment for created types" enabled="true" id="org.eclipse.jdt.ui.text.codetemplates.typecomment" name="typecomment">/** &#13;
* @ClassName: ${type_name} &#13;
* @Description: ${todo}(这里用一句话描述这个类的作用) &#13;
* @author ${user} &#13;
* @date ${date} ${time} &#13;
* @version 1.0&#13;
* ${tags} &#13;
*/</template><template autoinsert="false" context="fieldcomment_context" deleted="false" description="Comment for fields" enabled="true" id="org.eclipse.jdt.ui.text.codetemplates.fieldcomment" name="fieldcomment">/** &#13;
* @Fields ${field} : ${todo}(用一句话描述这个变量表示什么) &#13;
*/ </template><template autoinsert="false" context="methodcomment_context" deleted="false" description="Comment for non-overriding methods" enabled="true" id="org.eclipse.jdt.ui.text.codetemplates.methodcomment" name="methodcomment">/** &#13;
*&#13;
* @Title: ${enclosing_method} &#13;
* @Description: ${todo}(这里用一句话描述这个方法的作用) &#13;
* @param ${tags}    设定文件 &#13;
* @return ${return_type}    返回类型 &#13;
* @throws &#13;
*/</template><template autoinsert="false" context="overridecomment_context" deleted="false" description="Comment for overriding methods" enabled="true" id="org.eclipse.jdt.ui.text.codetemplates.overridecomment" name="overridecomment">/** (非 Javadoc) &#13;
* &lt;p&gt;Title: ${enclosing_method}&lt;/p&gt; &#13;
* &lt;p&gt;Description: &lt;/p&gt; &#13;
* ${tags} &#13;
* ${see_to_overridden} &#13;
*/</template><template autoinsert="false" context="delegatecomment_context" deleted="false" description="Comment for delegate methods" enabled="true" id="org.eclipse.jdt.ui.text.codetemplates.delegatecomment" name="delegatecomment">/** &#13;
* ${tags} &#13;
* ${see_to_target} &#13;
*/ </template><template autoinsert="true" context="newtype_context" deleted="false" description="Newly created files" enabled="true" id="org.eclipse.jdt.ui.text.codetemplates.newtype" name="newtype">${filecomment}
${package_declaration}

${typecomment}
${type_declaration}</template><template autoinsert="true" context="classbody_context" deleted="false" description="Code in new class type bodies" enabled="true" id="org.eclipse.jdt.ui.text.codetemplates.classbody" name="classbody">
</template><template autoinsert="true" context="interfacebody_context" deleted="false" description="Code in new interface type bodies" enabled="true" id="org.eclipse.jdt.ui.text.codetemplates.interfacebody" name="interfacebody">
</template><template autoinsert="true" context="enumbody_context" deleted="false" description="Code in new enum type bodies" enabled="true" id="org.eclipse.jdt.ui.text.codetemplates.enumbody" name="enumbody">
</template><template autoinsert="true" context="annotationbody_context" deleted="false" description="Code in new annotation type bodies" enabled="true" id="org.eclipse.jdt.ui.text.codetemplates.annotationbody" name="annotationbody">
</template><template autoinsert="true" context="catchblock_context" deleted="false" description="Code in new catch blocks" enabled="true" id="org.eclipse.jdt.ui.text.codetemplates.catchblock" name="catchblock">// ${todo} Auto-generated catch block
${exception_var}.printStackTrace();</template><template autoinsert="true" context="methodbody_context" deleted="false" description="Code in created method stubs" enabled="true" id="org.eclipse.jdt.ui.text.codetemplates.methodbody" name="methodbody">// ${todo} Auto-generated method stub
${body_statement}</template><template autoinsert="true" context="constructorbody_context" deleted="false" description="Code in created constructor stubs" enabled="true" id="org.eclipse.jdt.ui.text.codetemplates.constructorbody" name="constructorbody">${body_statement}
// ${todo} Auto-generated constructor stub</template><template autoinsert="true" context="getterbody_context" deleted="false" description="Code in created getters" enabled="true" id="org.eclipse.jdt.ui.text.codetemplates.getterbody" name="getterbody">return ${field};</template><template autoinsert="true" context="setterbody_context" deleted="false" description="Code in created setters" enabled="true" id="org.eclipse.jdt.ui.text.codetemplates.setterbody" name="setterbody">${field} = ${param};</template></templates>