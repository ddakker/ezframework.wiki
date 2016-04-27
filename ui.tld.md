### 페이징 처리

> SampleController.java

```java
@RequestMapping(value="/sample/list")
public String list(@ModelAttribute("test") Sample sample, ModelMap model) {
	sample.setEmail("ddakker@gmail.com");


	Paging<Sample> paging = sampleService.getSamples(sample);
	paging.setPaging(sample);

	model.addAttribute("paging", paging);
	return "sample/list";
}
```

> list.jsp

```jsp
<c:if test="${not empty paging }">
	<ui:paging value="${paging}"  /><!-- default mode="text", btnFirstNm="처음" btnPrevNm="이전" btnNextNm="다음" btnLastNm="마지막" -->

		<!-- 이미지 변경 -->
		<ui:paging value="${paging}" 
		   mode="image"
		   btnFirst="${url:img('/welfare_pms/images/common/btn_first.jpg')}"
		   btnPrev="${url:img('/welfare_pms/images/common/btn_prev.jpg')}"
		   btnNext="${url:resource('/resources/img/btn_next.jpg')}"
		   btnLast="${url:img('/welfare_pms/images/common/btn_last.jpg')}" />

		<!-- 텍스트 변경 -->
		<ui:paging value="${paging}" 
		   btnFirstNm="◁" 
		   btnPrevNm="&lt;"
		   btnNextNm="&gt;"
		   btnLastNm="▷"
							   />
</c:if>
```

![](https://raw.githubusercontent.com/ddakker/ezframework/master/documents/img/paging.png)

* 파일 업로드

* JSP Form

> write/edit.jsp

```jsp
<!-- 글 쓰기 사용 시 -->
<ui:fileForm height="200" /> <!-- height 생략 가능 -->

<!-- 
글 수정 사용 시 
boardFileList 부분은 List<Map<String, Object> 타입으로 넣는다.
-->
<ui:fileForm fileItemList="${boardFileList}" pkKey="seq" fileNmKey="fileName" /> <!-- height 생략 가능 -->
```

* Contoller

> SampleAct.java

```java
	@RequestMapping(value="/write/form", method = RequestMethod.GET)
	public String writeForm(@ModelAttribute("sampleParam") SampleParam sampleParam, Model model) {
		return "sample/writeForm";
	}
	
	@RequestMapping(value="/write", method = RequestMethod.POST)
	public String write(@ModelAttribute("sampleParam") SampleParam sampleParam, HttpServletRequest request, Model model) {
		String uploadDir = globalsProperties.getProperty("upload.dir");
		
		List<FileItem> fileItemList = MultipartHelper.getUploadFiles(request);
		for (FileItem fileItem : fileItemList) {
			String userId = "ddakker"; //UserDetailsHelper.getAuthenticatedUser().getUserId();
			String originalName		= fileItem.getOriginalName();
			String physicalName		= fileItem.getPhysicalName();
			// 1. File 이동
			String savePhysicalPath = MultipartHelper.save(fileItem.getFile(), userId + "_" + physicalName, uploadDir, "bbs");
			
			
			log.debug("originalName: {}", fileItem.getOriginalName());
			log.debug("physicalName: {}", fileItem.getPhysicalName());
			log.debug("savePhysicalPath: {}", savePhysicalPath);
			
			
			// 2. DB 저장
			// insert (board_seq, name, email) values (1, sampleParam.getName(), sampleParam.getEmail())
			// insert (seq, board_seq, originalName, physicalPath, board_file) values (1, 1, originalName, savePhysicalPath)
			
		}
		return "redirect:/sample/write/form";
	}
	
	
	@RequestMapping(value="/edit/form", method = RequestMethod.GET)
	public String editForm(@ModelAttribute("sampleParam") SampleParam sampleParam, Model model) {
		List<Map<String, Object>> boardFileList = new ArrayList<>();
		
		Map<String, Object> boardFileMap = new HashMap<>();
		boardFileMap.put("seq", 34);
		boardFileMap.put("fileName", "업로드된 파일 1.txt");
		boardFileList.add(boardFileMap);
		
		boardFileMap = new HashMap<>();
		boardFileMap.put("seq", 37);
		boardFileMap.put("fileName", "업로드된 파일 2.png");
		boardFileList.add(boardFileMap);
		
		
		model.addAttribute("boardFileList", boardFileList);
		return "sample/editForm";
	}
	
	@RequestMapping(value="/edit", method = RequestMethod.POST)
	public String edit(@ModelAttribute("sampleParam") SampleParam sampleParam, HttpServletRequest request, Model model) {
		String uploadDir = globalsProperties.getProperty("upload.dir");
		
		List<FileItem> fileItemList = MultipartHelper.getUploadFiles(request);
		for (FileItem fileItem : fileItemList) {
			String userId = "ddakker"; //UserDetailsHelper.getAuthenticatedUser().getUserId();
			String originalName		= fileItem.getOriginalName();
			String physicalName		= fileItem.getPhysicalName();
			// 1. File 이동
			String savePhysicalPath = MultipartHelper.save(fileItem.getFile(), userId + "_" + physicalName, uploadDir, "bbs");
			
			
			log.debug("originalName: {}", fileItem.getOriginalName());
			log.debug("physicalName: {}", fileItem.getPhysicalName());
			log.debug("savePhysicalPath: {}", savePhysicalPath);
			
			
			// 2. DB 저장
			// insert (board_seq, name, email) values (1, sampleParam.getName(), sampleParam.getEmail())
			// insert (seq, board_seq, originalName, physicalPath, board_file) values (1, 1, originalName, savePhysicalPath)
		}
		
		// 3. 삭제 파일 목록
		String seqs[] = request.getParameterValues("seq");	// file db table pk - ui:fileForm pkKey 정보
		for (String seq : seqs) {
			log.debug("del file seq: " + seq);
			
			// 4. 파일 PK 정보를 활용하여 DB 조회
			// select physicalPath from board_file where seq = #{seq}
			String physicalPath = "";
			new File(physicalPath).delete();
			
			// 4. 파일 PK 정보를 활용하여 DB 삭제
			// delete from board_file where seq = #{seq}
		}

		return "redirect:/sample/edit/form";
	}
```

![](https://raw.githubusercontent.com/ddakker/ezframework/master/documents/img/fileupload.png)